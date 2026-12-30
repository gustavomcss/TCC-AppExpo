# Backend do TRACE (PocketBase)

O backend é um PocketBase autogerenciado. Toda regra de acesso e de integridade fica aqui, nas API Rules e nos hooks, e não no app.

## Instância

| Item              | Valor                                                          |
| ----------------- | -------------------------------------------------------------- |
| URL pública       | `https://tcc-pb.wizecode.com.br` (painel em `/_/`)             |
| Versão            | PocketBase v0.40.5                                             |
| Onde roda         | Contêiner Docker gerenciado pelo Coolify, no servidor `wcs-01` |
| HTTPS             | Cloudflare Tunnel até o contêiner                              |
| Dados (`pb_data`) | Volume Docker `pocketbase-data`, montado em `/app/pb_data`     |
| Coolify           | Recurso "TCC PocketBase", ambiente `production`                |
| Migrações         | Bind mount de `backend/pb_migrations` em `/app/pb_migrations`  |
| Hooks             | Bind mount de `backend/pb_hooks` em `/app/pb_hooks`            |

A origem dos bind mounts é o checkout deste repositório no servidor (a pasta `backend/`). Isso tem duas consequências:

- Tudo que estiver em `pb_migrations` roda no próximo restart do contêiner. Não deixe migração incompleta ali.
- Os hooks recarregam sozinhos quando um arquivo de `pb_hooks` muda. Trocar de branch muda o que a produção carrega na hora.

### Limite de requisições (rate limiting)

A instância de produção tem o rate limiting do PocketBase ligado (Settings, Application, "Rate limiting"), com as regras padrão: `*:auth` 2 requisições por 3 s por IP, `*:create` 20 por 5 s, `/api/batch` 3 por 1 s e `/api/` 300 por 10 s. O acesso passa pelo Cloudflare Tunnel, então o painel "IP proxy headers" deve ter `CF-Connecting-IP` em "Trusted IP proxy headers": sem isso o PocketBase vê todos os usuários com o IP do túnel e divide o mesmo contador entre eles. O app trata o `429`: no login mostra "Muitas tentativas" e a revalidação da sessão não desloga o usuário. A configuração é do painel, não do repositório.

## Superadmin

O superadmin é o superuser do PocketBase. Ele entra só pelo painel `/_/`, fora do app, e cria e gerencia os supervisores. As credenciais ficam no gerenciador de senhas do responsável e **nunca** entram no repositório, no `.env` ou em issues.

## Verificações

Saúde da API pelo domínio público:

```bash
curl -i https://tcc-pb.wizecode.com.br/api/health
```

A resposta esperada é `200` com `{"message":"API is healthy."}`.

Persistência: depois de reiniciar o contêiner pelo Coolify, o login do superadmin no `/_/` precisa continuar funcionando. Se o painel pedir para criar o primeiro superuser, o `pb_data` não foi persistido.

## Rodar localmente

Para desenvolver ou testar sem tocar na produção, suba um PocketBase próprio na sua máquina. Os comandos partem de `backend/` e foram conferidos no Linux; no macOS troque `linux_amd64` pelo arquivo da sua plataforma (`darwin_arm64`, `darwin_amd64` ou `linux_arm64`, na página de [releases](https://github.com/pocketbase/pocketbase/releases/tag/v0.40.5)). Precisam de `curl` e `unzip`.

**1. Baixar o PocketBase** (a mesma versão da produção) para `backend/.pocketbase/`, que o git ignora e onde `npm test` também procura o binário:

```bash
mkdir -p .pocketbase/0.40.5
```

```bash
curl -L -o .pocketbase/0.40.5/pocketbase.zip https://github.com/pocketbase/pocketbase/releases/download/v0.40.5/pocketbase_0.40.5_linux_amd64.zip
```

```bash
unzip -o .pocketbase/0.40.5/pocketbase.zip pocketbase -d .pocketbase/0.40.5
```

**2. Criar o superadmin** (e-mail e senha que só valem nesta instância local; ficam em `.pocketbase/0.40.5/pb_data`, também ignorado pelo git):

```bash
.pocketbase/0.40.5/pocketbase superuser create admin@exemplo.com 'uma-senha-forte-123'
```

**3. Subir o servidor e aplicar as migrações.** O `serve` aplica sozinho todas as migrações de `pb_migrations` que ainda não rodaram (uma pasta de dados nova recebe as 11, em ordem) e carrega os hooks de `pb_hooks`:

```bash
.pocketbase/0.40.5/pocketbase serve --http=0.0.0.0:8090 --migrationsDir=pb_migrations --hooksDir=pb_hooks --automigrate=false
```

- `--http=0.0.0.0:8090` deixa o celular da mesma rede Wi-Fi alcançar o servidor; sem a opção, ele só atende o próprio computador (`127.0.0.1:8090`).
- `--automigrate=false` impede que alterações feitas pelo painel gravem arquivos novos em `pb_migrations`. Mudança de esquema ou de regra é migração escrita à mão (veja [Gerar uma migração](#gerar-uma-migração)).
- Os hooks recarregam sozinhos quando um arquivo de `pb_hooks` muda.

Confira em outro terminal. A resposta esperada é `200` com `{"message":"API is healthy."}`, e o painel abre em <http://127.0.0.1:8090/_/> (entre com o superadmin do passo 2):

```bash
curl -i http://127.0.0.1:8090/api/health
```

**4. Criar o primeiro supervisor.** Não existe auto-cadastro e só o supervisor cria motoristas, então o primeiro supervisor nasce no painel: **Collections → users → New record**, com `email`, `password` e `passwordConfirm` (mínimo de 8 caracteres), `name`, `role = supervisor` e **`active` ligado** (o campo nasce desligado, e usuário inativo não consegue entrar). Os motoristas, os veículos e todo o resto são cadastrados depois, pelo próprio app, entrando como esse supervisor (cards "Gestão de motoristas" e "Gestão de veículos" em Serviços).

**5. Apontar o app para a instância local.** Em `frontend/.env`, troque a URL e reinicie o `npm start` (use `npm start -- --clear` se o app ainda usar a URL antiga):

| Onde o app roda              | `EXPO_PUBLIC_POCKETBASE_URL`                                 |
| ---------------------------- | ------------------------------------------------------------ |
| Celular com o Expo Go        | `http://<IP do computador na rede>:8090` (celular e computador na mesma rede) |
| Emulador Android             | `http://10.0.2.2:8090`                                       |
| Simulador iOS (macOS)        | `http://127.0.0.1:8090`                                      |

**Recomeçar do zero:** pare o servidor e apague `.pocketbase/0.40.5/pb_data`; os passos 2 a 4 criam tudo de novo. Para rodar os testes de API, que sobem instâncias descartáveis à parte e não usam esta, veja [Testes](#testes).

## Migrações

O esquema (coleções, campos, índices) e as API Rules são versionados como arquivos em `backend/pb_migrations/`, commitados no repositório (RNF07). Qualquer mudança de esquema ou de regra entra como uma nova migração na mesma PR da issue. Uma instância vazia reproduz o esquema inteiro aplicando esses arquivos em ordem; hoje o arquivo inicial é `1792539204_create_trace_collections.js` (I-03).

Cada arquivo tem uma função de subida e uma de descida (`migrate((app) => {...}, (app) => {...})`). Nunca edite nem renomeie uma migração já aplicada na produção: o PocketBase registra o nome do arquivo, então um arquivo renomeado roda de novo e falha (por exemplo, "Collection name must be unique"). Crie outra.

### Gerar uma migração

Como `pb_migrations/` deste checkout é a pasta que a produção carrega (veja [Instância](#instância)), **escreva e teste a migração numa cópia** e só depois copie o arquivo completo para o repositório. O binário baixado pelos testes serve para isso (rode `npm test` uma vez para baixá-lo). Os comandos abaixo partem de `backend/`:

```bash
SCRATCH=$(mktemp -d) && cp -r pb_migrations pb_hooks "$SCRATCH" && echo "$SCRATCH"
```

```bash
.pocketbase/0.40.5/pocketbase migrate create nome_da_mudanca --dir="$SCRATCH/pb_data" --migrationsDir="$SCRATCH/pb_migrations"
```

O comando mostra o caminho do arquivo e pergunta `(y/N)`: digite `y` e Enter. Em caso de êxito, aparece `Successfully created file ".../pb_migrations/<timestamp>_nome_da_mudanca.js"`, e o arquivo novo está na cópia, ao lado do inicial. O prefixo é o horário Unix em segundos; ele define a ordem de aplicação. O modelo gerado usa `//` e 2 espaços: reescreva com os padrões do projeto (4 espaços, comentários `/* */` em inglês, `/** */` para documentar). Use a API de migrações da v0.23+ (`app.findCollectionByNameOrId`, `app.save`, `Collection`, `fields.add`).

Também é possível alterar o esquema pelo painel `/_/` de uma instância **local** (nunca da produção) e usar o arquivo que o PocketBase grava sozinho (`--automigrate`, ligado por padrão) como ponto de partida, ou `migrate collections` para um retrato do esquema atual. Revise o arquivo antes de commitar, porque ele precisa funcionar também em uma instância vazia.

### Aplicar e reverter

```bash
.pocketbase/0.40.5/pocketbase migrate up --dir="$SCRATCH/pb_data" --migrationsDir="$SCRATCH/pb_migrations"
```

- `migrate up` aplica só as migrações novas; rodar de novo responde "No new migrations to apply". O `serve` já aplica as pendentes ao iniciar.
- `migrate down 1` reverte a última migração aplicada (pede confirmação). A reversão falha se houver registros nas coleções que seriam apagadas.
- Na produção não há comando manual: copie o arquivo para `backend/pb_migrations/` neste checkout, faça merge e reinicie o contêiner pelo Coolify. A migração roda no restart.

Alterar coleções pelo painel da **produção** grava um arquivo novo direto em `backend/pb_migrations/` por causa do bind mount, fora de qualquer branch. Evite; se acontecer, revise e commite o arquivo, ou apague-o.

### Testar em uma instância vazia

`tests/migrations.test.js` (parte do `npm test`) cria uma pasta de dados vazia, aplica todas as migrações versionadas, confirma que uma segunda aplicação não faz nada e que a última migração pode ser revertida e reaplicada. `tests/collections.test.js` confere o esquema resultante (campos, enums, relações). Para ver à mão, use os comandos acima numa cópia nova.

## Resumo de regras e hooks por coleção

A integridade do TRACE é sustentada em quatro camadas, nesta ordem de preferência: **campos e índices** (tipo, limites, obrigatório, unicidade, no esquema), **API Rules** (quem pode listar, ver, criar, editar e excluir, e com quais campos), **hooks** em `pb_hooks/` (o que precisa consultar o banco ou o relógio do servidor) e, por cima, a validação do app, que só dá feedback antes. Duas regras valem em tudo:

- Toda regra não nula começa com `@request.auth.active = true` (RB18): usuário inativo não acessa nada, mesmo com a sessão aberta.
- Uma regra `null` é "só superuser". `delete` é `null` em `routes`, `complaints`, `fuels`, `oils` e `repairs` para sempre (RB17). As recusas dos hooks valem também para o superuser; as exceções são o `author.pb.js` e o `active` na criação de veículo, que mantêm o valor que o superuser enviar.

Cada linha abaixo diz o que sustenta cada regra de negócio; o detalhe, as respostas de erro e os testes de cada uma estão nas seções seguintes.

| Coleção | API Rules (migração) | Hooks (`pb_hooks/`) | Campos e índices | Regras de negócio |
| --- | --- | --- | --- | --- |
| `users` | Lista e vê o próprio, e o supervisor todos; só o supervisor cria, e só `motorista`; o usuário edita só `photo` e a senha; o supervisor edita de um motorista só `name`, `photo`, `active` e a senha; só o supervisor exclui, e só motorista (`1792601121`, `1792705420`, `1792957049`) | `users.pb.js`: recusa desativar com rota aberta (`user_has_open_route`), excluir com registros (`user_has_records`) e a troca de e-mail por link | `authRule` `active = true` (`1792611533`); `role` e `active` | RB18, RB19 |
| `vehicles` | Qualquer usuário ativo lista e vê; só o supervisor cria, edita (sem mexer no `odometer`) e exclui (`1792601121`) | `vehicles.pb.js`: `odometer` obrigatório e numérico na criação, veículo criado nasce ativo, recusa inativar com rota aberta (`vehicle_has_open_route`) e excluir com registros (`vehicle_has_records`); `vehicle_plate.pb.js`: placa equivalente (`validation_not_unique`); `decimal_fields.pb.js` | `pattern` da placa `AAA-0A00` (`1792617392`), índices únicos `idx_vehicles_plate` e `idx_vehicles_plate_canonical` (`1792622079`), `odometer` de 0 a 999.999,99 | RB03, RB09, RB12, RB16, RB20 |
| `vehicle_availability` (view) | Qualquer usuário ativo lista e vê (`1793056826`) | — | Só os ids dos veículos com rota `aberta` | RB01 (o app mostra os ocupados sem expor a rota alheia) |
| `routes` | Lista e vê o autor, e o supervisor todas; cria qualquer usuário, só `aberta` e sem dados de retorno; finaliza só o autor (uma vez), encerra só o supervisor, o resto fica fixo (`1793049600`) | `routes.pb.js`: `km_departure` numérico, uma rota aberta por veículo e por motorista (`vehicle_in_open_route`, `user_in_open_route`), veículo ativo (`vehicle_inactive`), retorno maior que a saída e que a denúncia pendente (`km_return_not_greater`), `date_return` e `odometer` na finalização (mesma transação), encerramento sem denúncia pendente (`route_has_pending_complaint`); `author.pb.js`; `decimal_fields.pb.js` | Índices únicos parciais `idx_routes_open_vehicle` e `idx_routes_open_user` (`WHERE status = 'aberta'`) | RB01, RB02, RB03, RB05, RB09, RB10, RB12, RB13, RB15, RB17, RB21 |
| `complaints` | Lista e vê o autor da `route_current`, e o supervisor todas; cria só o autor da rota, `pendente`; revisa só o supervisor (também a própria), só `pendente`, só `status` (`1793196483`) | `complaints.pb.js`: rota `aberta` (`route_not_open`), km diferente da saída (`km_equals_departure`), `route_previous` e `reviewed` do servidor, e na aprovação a correção de km em transação (`km_correction_inconsistent`); `decimal_fields.pb.js` | Índice único `idx_complaints_route_current`; foto obrigatória (JPEG, PNG ou WebP) | RB05, RB06, RB07, RB08, RB11, RB14, RB17 |
| `fuels`, `oils`, `repairs` | Lista e vê o autor, e o supervisor todos; cria qualquer usuário; edita só o autor, sem mudar veículo, km nem autor (`1792601121`, `1793388044`) | `service_records.pb.js`: veículo ativo (`vehicle_inactive`); `author.pb.js`; `decimal_fields.pb.js` | `created` autodate só de criação; km e valores de 0 a 999.999,99 | RB04, RB09, RB12, RB16, RB17, RNF05 |

### Hooks

| Arquivo | Evento | Coleções | O que faz | Código de erro (campo) |
| --- | --- | --- | --- | --- |
| `author.pb.js` | `onRecordCreateRequest` | `routes`, `fuels`, `oils`, `repairs` | Grava o autor (`user`) a partir do usuário autenticado, descartando o do corpo | — |
| `decimal_fields.pb.js` | `onRecordValidate` | `vehicles`, `routes`, `complaints`, `fuels`, `oils`, `repairs` | No máximo duas casas decimais em km e valores (RB16) | `validation_too_many_decimals` (o campo) |
| `vehicles.pb.js` | `onRecordCreateRequest`, `onRecordUpdateRequest`, `onRecordDeleteRequest` | `vehicles` | `odometer` numérico na criação e veículo nasce ativo; não inativa com rota aberta; não exclui com registros (RB12) | `validation_required`, `validation_invalid_value` (`odometer`), `vehicle_has_open_route` (`active`), `vehicle_has_records` (`id`) |
| `vehicle_plate.pb.js` | `onRecordValidate` | `vehicles` | Placa antiga e Mercosul equivalente são a mesma (RB20) | `validation_not_unique` (`plate`) |
| `routes.pb.js` | `onRecordCreateRequest`, `onRecordCreate`, `onRecordValidate`, `onRecordUpdateRequest` | `routes` | `km_departure` numérico e igual ao `odometer`; uma rota aberta por veículo e por motorista; veículo ativo; retorno maior que a saída e que a denúncia pendente; ao finalizar grava `date_return` e o `odometer` (RB03) na mesma transação; recusa encerrar com denúncia pendente | `validation_required`, `validation_invalid_value` (`km_departure`), `vehicle_in_open_route` (`vehicle`), `user_in_open_route` (`user`), `vehicle_inactive` (`vehicle`), `km_departure_not_odometer` (`km_departure`), `km_return_not_greater` (`km_return`), `route_has_pending_complaint` (`status`) |
| `complaints.pb.js` | `onRecordCreate`, `onRecordUpdateRequest` | `complaints` | Rota aberta e km diferente da saída; grava `route_previous` e `reviewed`; ao aprovar corrige `km_departure`, o `km_return` da rota anterior e o `odometer` em uma transação (RB06, RB07, RB14) | `route_not_open` (`route_current`), `km_equals_departure` (`km_complaint`), `km_correction_inconsistent` (`status`) |
| `service_records.pb.js` | `onRecordCreate` | `fuels`, `oils`, `repairs` | Recusa registro em veículo inativo (RB12) | `vehicle_inactive` (`vehicle`) |
| `users.pb.js` | `onRecordUpdateRequest`, `onRecordRequestEmailChangeRequest`, `onRecordDeleteRequest` | `users` | Não desativa com rota aberta; não exclui com registros; fecha a troca de e-mail por link (RB18, RB19) | `user_has_open_route` (`active`), `user_has_records` (`id`), `403` na troca de e-mail |

O servidor responde com o `code` e uma mensagem em inglês; o app nunca mostra o texto, e sim a tradução por `code` em `frontend/src/services/serverErrors.ts`. Uma recusa vinda de uma API Rule não traz `code` de campo (listagem `200` vazia, visualização `404`, criação `400`, edição e exclusão `403` ou `404`): o app mostra "Ação não permitida". Cada hook e cada regra tem teste em `backend/tests` (`npm test`).

## API Rules

A migração `1792601121_set_base_api_rules.js` (I-05) é a linha de base de acesso por perfil. Uma regra `null` significa "só superuser".

| Coleção                                | Listar e ver                      | Criar                                    | Editar                                    | Excluir     |
| -------------------------------------- | --------------------------------- | ---------------------------------------- | ----------------------------------------- | ----------- |
| `users`                                | o próprio usuário; supervisor: todos | supervisor, só `motorista` (RB19)     | veja [Usuários](#usuários-rb19) (I-11)    | supervisor, só `motorista` sem registros (I-15) |
| `vehicles`                             | qualquer usuário autenticado      | supervisor                               | supervisor, sem alterar o `odometer` (RB09) | supervisor |
| `routes`                               | o autor; supervisor: todos        | autenticado, rota `aberta` e sem dados de retorno (I-18) | veja [Rotas](#rotas-rb01-rb02-rb03-rb13-rb15-rb17) (I-18) | `null` (RB17) |
| `fuels`, `oils`, `repairs`             | o autor; supervisor: todos        | autenticado, veículo ativo, autor definido pelo servidor (I-19) | só o autor, sem mudar veículo, km nem autor (I-31) | `null` (RB17) |
| `complaints`                           | o autor da `route_current`; supervisor: todos | só quem é o usuário da `route_current`, `pendente` (I-27) | só o supervisor, para revisar (I-27) | `null` (RB17) |

- O autor de `routes`, `fuels`, `oils` e `repairs` é gravado por `pb_hooks/author.pb.js` a partir do usuário autenticado. O `user` enviado no corpo é descartado.
- A placa de `vehicles` segue `AAA-0A00` (maiúsculas, 8 caracteres com o hífen), por `pattern` na migração `1792617392_restrict_vehicle_plate_format.js`. Placas já salvas só são conferidas quando o veículo é salvo de novo. `pb_hooks/vehicles.pb.js` recusa a criação sem `odometer` numérico (o campo não é `required` porque o PocketBase rejeitaria o 0) e grava como ativo o veículo criado por um usuário; o superusuário mantém o `active` que enviar. O mesmo hook recusa a inativação de veículo com rota aberta (`vehicle_has_open_route` em `active`, RB12) e a exclusão de veículo com rota, abastecimento, troca de óleo ou manutenção (`vehicle_has_records` em `id`, RB12), e o caminho para esses é inativar; a denúncia entra pela rota. Testes em `tests/vehicle-management.test.js`.
- Placa antiga e Mercosul equivalente são a mesma placa (RB20): o 5º caractere é dígito no formato antigo e a letra de A a J no Mercosul (`ABC-1323` = `ABC-1D23`). `pb_hooks/vehicle_plate.pb.js` recusa a placa equivalente à de outro veículo com `validation_not_unique`, e o índice único `idx_vehicles_plate_canonical` (migração `1792622079_restrict_plate_equivalence.js`) garante no banco. A migração falha se já houver veículos com placas equivalentes: remova-os antes. Mudar a placa do próprio veículo para a equivalente é permitido (é a conversão).
- Uma listagem sem permissão responde `200` com a lista vazia, e uma visualização, `404`. Regra `null` responde `403`.
- Um motorista só enxerga as próprias rotas, então a checagem de "veículo já em rota aberta" feita pelo app (RB01) não vê rotas de outros motoristas. Quem garante a regra é o servidor (I-18, veja [Rotas](#rotas-rb01-rb02-rb03-rb13-rb15-rb17)).

### Rotas (RB01, RB02, RB03, RB13, RB15, RB17)

A migração `1793049600_set_route_rules.js` e o hook `pb_hooks/routes.pb.js` (I-18) definem o ciclo de vida da rota. As regras mantêm a condição de usuário ativo (RB18).

| Operação                 | Quem                      | Condição                                                                                          |
| ------------------------ | ------------------------- | ------------------------------------------------------------------------------------------------- |
| Criar                    | qualquer usuário          | `status = "aberta"`, sem `km_return`, `obs_return` nem `date_return`; `km_departure` obrigatório |
| Finalizar (`finalizada`) | só o autor, uma vez       | rota `aberta`; `km_return` maior que `km_departure`; só `status`, `km_return` e `obs_return` mudam |
| Encerrar (`encerrada`)   | só o supervisor           | rota `aberta`; sem `km_return` nem `obs_return` no pedido                                          |
| Qualquer edição depois   | ninguém (só o superuser)  | rota `finalizada` ou `encerrada` não muda mais (RB17)                                             |

- **Uma rota aberta por veículo e por motorista (RB01, RB02):** `pb_hooks/routes.pb.js` recusa a criação com `400` e `data.vehicle.code = "vehicle_in_open_route"` ou `data.user.code = "user_in_open_route"`. Só rotas `aberta` contam, então `finalizada` e `encerrada` liberam o veículo e o motorista (RB15). Os índices únicos parciais `idx_routes_open_vehicle` e `idx_routes_open_user` garantem isso no banco mesmo com duas requisições simultâneas. **A migração falha se já houver duas rotas abertas do mesmo veículo ou motorista na base:** encerre as sobras pelo painel antes de reiniciar a produção.
- **Veículo inativo (RB12):** não recebe rota nova (`data.vehicle.code = "vehicle_inactive"`).
- **Km de saída:** é obrigatório e numérico na criação (o campo não é `required` porque o PocketBase rejeitaria o 0), com duas casas (RB16). Deve ser igual ao `odometer` do veículo (RB03, RB09): outro valor é recusado com `400` e `data.km_departure.code = "km_departure_not_odometer"`, para o superuser também. Sem isso, uma requisição direta abriria a rota num km baixo e a finalização rebaixaria o `odometer`.
- **Veículo que não existe:** é apontado em `data.vehicle` (`validation_required` ou `validation_missing_rel_records`), não como recusa vazia.
- **Retorno maior que a saída (RB13):** vale em todo salvamento de rota `finalizada`, inclusive de uma correção futura (I-30): `400` com `data.km_return.code = "km_return_not_greater"`.
- **Finalização:** `date_return` é gravada pelo servidor e o `odometer` do veículo passa a ser o `km_return` (RB03), na mesma transação da rota (se o veículo não puder ser salvo, a rota continua aberta). O `odometer` só muda por esse hook (RB09). O encerramento não mexe em km nem no `odometer`, e rota `encerrada` não entra na conta.
- **Encerrar só sem denúncia pendente (RB21, I-30):** o hook recusa o encerramento de rota com denúncia `pendente` com `400` e `data.status.code = "route_has_pending_complaint"`, para o superuser também. O supervisor revisa a denúncia e depois encerra; com a rota aberta, reprovar é sempre possível, então não há impasse. A denúncia nunca é excluída (RB17), e a pendente fica só em rota aberta ou finalizada. Depois de aprovada ou reprovada, o encerramento funciona como antes (RB15).
- **Campos fixos:** `user`, `vehicle`, `itinerary`, `km_departure`, `obs_departure`, `date_departure` e `date_return` não mudam por pedido. O pedido de edição precisa trazer o `status`.
- Uma edição recusada pela regra responde com o erro de regra do PocketBase (sem `code` de campo): o app mostra "Ação não permitida". O superuser não passa pelas regras e pode reabrir ou corrigir uma rota pelo painel, mas a recusa de duas rotas abertas e o `km_return` maior que a saída valem também para ele.

Testes em `tests/route-rules.test.js`. Rotas criadas por superuser nos outros testes precisam de motorista e veículo próprios, porque a recusa vale para ele também.

### Denúncias (RB05, RB06, RB08, RB11, RB17)

A migração `1793196483_set_complaint_rules.js` e o hook `pb_hooks/complaints.pb.js` (I-27) definem o ciclo de vida da denúncia. As regras mantêm a condição de usuário ativo (RB18). A denúncia não tem campo de autor: o denunciante é o `user` da `route_current`.

| Operação | Quem                               | Condição                                                                                               |
| -------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Criar    | só o autor da `route_current`      | `status = "pendente"`, sem `reviewed` nem `route_previous` no pedido; rota `aberta`; km diferente do de saída |
| Revisar  | só o supervisor, inclusive a própria denúncia (RB08) | denúncia `pendente`; o pedido traz `status` `aprovada` ou `reprovada` e nenhum outro campo mudado |
| Depois   | ninguém (só o superuser)           | denúncia revisada não muda mais (RB17); `delete` segue `null`                                          |

- **Uma por rota (RB11):** o índice único `idx_complaints_route_current` (I-03) recusa a segunda com `400` e `data.route_current.code = "validation_not_unique"`.
- **Só com a rota aberta (RB11):** o hook recusa com `data.route_current.code = "route_not_open"` quando a rota está `finalizada` ou `encerrada`, para o superuser também. Quem não é o autor da rota é barrado pela regra (`400` sem `code` de campo).
- **Km diferente do de saída (RB11):** `data.km_complaint.code = "km_equals_departure"`. As duas casas e o intervalo (RB16) são os dos outros decimais.
- **`route_previous` é do servidor (RB06):** o hook grava a rota imediatamente anterior do mesmo veículo, seja qual for o status, ou deixa vazio se não houver. O pedido não pode enviá-lo, para a denúncia não apontar para uma rota de outro veículo (a correção da I-30 usa esse campo).
- **Revisão:** `reviewed` é gravado pelo servidor com o relógio dele quando o `status` sai de `pendente`; o pedido não pode enviá-lo. Os outros campos (`route_current`, `route_previous`, `km_complaint`, `photo`) ficam fixos.
- **Aprovar corrige os km, em uma transação (RB06, RB07, I-30):** o `onRecordUpdateRequest` do mesmo hook salva a revisão e as correções juntas, ou nada. A reprovação não altera km nenhum.

| Situação ao aprovar                                          | Rota da denúncia      | Rota anterior (`route_previous`)    | `odometer` do veículo                       |
| ------------------------------------------------------------ | --------------------- | ----------------------------------- | ------------------------------------------- |
| Anterior `finalizada` e é a última `finalizada` do veículo   | `km_departure` = km informado | `km_return` = km informado  | = km informado                              |
| Anterior `finalizada`, mas a rota da denúncia (ou outra mais nova) já foi finalizada | `km_departure` = km informado | `km_return` = km informado | não muda (a última `finalizada` é outra rota) |
| Anterior `encerrada` ou sem rota anterior                    | `km_departure` = km informado | não muda                    | não muda                                    |
| Correção inconsistente (RB14)                                | recusada, nada muda   | recusada, nada muda                 | não muda                                    |
| Reprovação                                                   | não muda              | não muda                            | não muda                                    |

- **Inconsistência (RB14):** se a correção deixasse o `km_return` da rota anterior menor ou igual ao `km_departure` dela, ou ao km de uma denúncia `pendente` dessa rota (o piso da RB13), o servidor responde `400` com `data.status.code = "km_correction_inconsistent"` e nada é salvo, nem a revisão. É um código só; a mensagem em inglês diz quando a rota anterior tem denúncia pendente (revise-a primeiro). Vale para o superuser também. Reprovar nunca é recusado. Não há regra de ordem de revisão: com duas denúncias enfileiradas no mesmo veículo, a RB14 protege os dados em qualquer ordem (cenários nos testes).
- **Rota da denúncia:** o `km_departure` é corrigido seja qual for o status dela. Se ela já foi finalizada, o `km_return` precisa continuar maior que o novo `km_departure`, senão é a mesma recusa (a RB13 vale em todo salvamento de rota `finalizada`).
- A transação troca o `e.app` do evento pelo `txApp`, como a finalização da rota; a recusa depois de salva a revisão desfaz a revisão junto, provado forçando a falha do último passo (o salvamento do veículo).
- **Não bloqueia a rota (RB05):** a denúncia pendente não impede finalizar a rota, e o supervisor revisa depois da finalização.

Testes em `tests/complaint-rules.test.js` (ciclo de vida) e `tests/complaint-correction.test.js` (correções de km, RB14 e RB21). Como o hook vale para o superuser também, um teste que precisa de denúncia numa rota já finalizada cria a denúncia com a rota aberta e finaliza a rota depois.

### Registros de serviço (RB04, RB09, RB12, RB17, RNF05)

As regras de `fuels`, `oils` e `repairs` vêm da I-05 e da I-07, sem migração nova na I-19: qualquer motorista ou supervisor ativo cria, o autor é gravado por `pb_hooks/author.pb.js` (o `user` do corpo é descartado, e pode ser omitido), `created` é do servidor e o delete segue `null`. O hook `pb_hooks/service_records.pb.js` (I-19) soma o que a regra não expressa:

- **Veículo inativo (RB12):** a criação é recusada com `400` e `data.vehicle.code = "vehicle_inactive"`, para o superuser também. Os registros já salvos continuam no histórico, e reativar o veículo libera a criação de novo.
- **Km informativo (RB04, RB09):** o `km_fuel`, o `km_oil` e o `km_repair` não alteram o `odometer`, seja o km maior, menor ou igual a ele.
- **Edição (I-31, RB17):** a migração `1793388044_set_service_record_edit_rules.js` libera o update só ao autor (`user = @request.auth.id`, nem o supervisor edita registro alheio), com a condição de usuário ativo (RB18). Mudam só os campos não sensíveis: tipo, litros e valor em `fuels`; tipo e valor em `oils`; descrição e valor em `repairs`. `user`, `vehicle` e o km (`km_fuel`, `km_oil`, `km_repair`) ficam fixos por `:changed = false`, então um pedido que mude um deles é recusado por inteiro (`403` ou `404`, sem `code` de campo: o app mostra "Ação não permitida"), e um formulário que devolva o valor já salvo é aceito. `created` é autodate só de criação: um `created` no corpo é ignorado, não recusado, e a data fica a do servidor (RNF05). Os decimais e os obrigatórios valem na edição como na criação (valor, litros e km positivos, até 999.999,99, duas casas, RB16). A edição não toca o `odometer` (RB04) e continua possível depois que o veículo é inativado, porque o veículo não muda. O delete segue `null` (RB17).
- **Rotas e denúncias (RB17):** não ganharam regra nova. Já mudam só pelos fluxos previstos (finalização pelo autor, encerramento, revisão e correção de km), e `tests/service-record-edit.test.js` confere que nenhum outro caminho de edição ou de exclusão existe.

Testes de criação em `tests/service-records.test.js` e de edição em `tests/service-record-edit.test.js`. A recusa vale para o superuser também, então um teste que precisa de histórico num veículo inativo cria o registro antes de inativar o veículo.

### Consultas do histórico (RF17, RB10)

A aba Histórico (I-33) não tem regra, hook nem migração própria: ela lê `routes`, `complaints`, `fuels`, `oils` e `repairs` pelas listRules que já existem, então o motorista recebe só os próprios registros e o supervisor os de todos, qualquer que seja o filtro. O app manda o filtro ao servidor (`buildHistoryFilter`, em `frontend/src/services/history.ts`) e lê uma página de 10 por vez, do mais recente ao mais antigo:

- **Veículo:** `vehicle.model ~ ...`, `vehicle.plate ~ ...` (o app põe o hífen de volta depois do 3º caractere, então "abc1d" acha `ABC-1D23`) e `vehicle.type = ...`. Em `complaints` o caminho passa pela rota: `route_current.vehicle.*`.
- **Motorista (só na busca do supervisor):** `user.name ~ ...` (em `complaints`, `route_current.user.name`), como mais uma alternativa do mesmo texto de busca. Para o motorista a busca não inclui o nome, porque ele só lê os próprios registros.
- **Período:** `created >= ... && created < ...` (em `routes`, `date_return`), com os limites do mês no fuso do aparelho. Rotas só entram com `status = "finalizada"` (RB10).
- **Ordem e páginas:** `-created` (em `routes`, `-date_return`), `page` e `perPage`; uma página além do fim responde `200` vazia.

Testes em `tests/history-queries.test.js`: quem lê o quê em cada módulo, os filtros de veículo e de motorista (inclusive pela rota da denúncia, que não alarga o que o motorista lê), o período (início incluído, fim excluído), os filtros combinados, as páginas sem lacuna nem repetição e os `expand` que os cards leem.

### Consultas do relatório financeiro (RF22)

O relatório financeiro (I-36) também não tem regra, hook nem migração própria. **Decisão: a soma é feita no app.** O servidor só filtra (`buildReportFilter`, em `frontend/src/services/reports.ts`) e devolve, de cada serviço, o `cost` e o veículo expandido; o app agrupa por veículo e soma em centavos (`buildReport`, em `frontend/src/services/reportTotals.ts`). Os totais saem dos mesmos registros que o Histórico lista, e nenhum endpoint novo precisa de regra de acesso própria: `fuels`, `oils` e `repairs` seguem as listRules da #5, então o motorista que fizesse a mesma consulta receberia só os próprios registros.

- **Campos lidos:** `fields=id,cost,created,vehicle,expand.vehicle` com `expand=vehicle`, sem página (o SDK lê em blocos até acabar).
- **Período:** `created >= ... && created < ...`, o início incluído e o fim excluído; num período personalizado o último dia digitado entra, então o fim é o começo do dia seguinte. Os atalhos têm os mesmos limites do Histórico, e sem período nenhum ("Todo o período") o filtro não tem data.
- **Veículo:** `vehicle.model ~ ...` ou `vehicle.plate ~ ...` (com o hífen de volta depois do 3º caractere) e `vehicle.type = ...`. Veículo inativo com registros no período aparece (RB12).
- **Serviço:** o app só lê a coleção escolhida; sem escolha, lê as três.

Testes em `tests/report-queries.test.js`: os campos devolvidos, os totais por serviço, por veículo e geral conferidos em centavos contra os registros criados, o veículo inativo, o período (início incluído, fim excluído), os filtros de tipo e de busca (e a combinação deles) e o motorista que lê só o que criou.

### Consultas dos relatórios adicionais (RF23)

Os relatórios de km rodados e de denúncias (I-38) também não têm regra, hook nem migração própria, e seguem a mesma decisão do financeiro: o servidor só filtra e o app agrupa e soma (`loadKmReport` e `loadComplaintReport`, em `frontend/src/services/reports.ts`; `buildKmReport` e `buildComplaintReport`, em `kmTotals.ts` e `complaintTotals.ts`). Os dois leem `routes` e `complaints` pelas listRules que já existem, então o motorista que fizesse a mesma consulta receberia só as próprias rotas e as denúncias das próprias rotas.

- **Km rodados:** `status = "finalizada"` (RB10) com `date_return >= ... && date_return < ...` (a rota entra no período pelo retorno, como no Histórico) e `vehicle.type = ...`, lendo `fields=id,km_departure,km_return,vehicle,expand.vehicle` com `expand=vehicle`. O km de uma rota é `km_return - km_departure`, o mesmo "X km rodados" do card do Histórico, somado em centésimos. Rota `aberta` e `encerrada` ficam de fora, e a rota de uma denúncia aprovada entra com o `km_departure` já corrigido (RB06).
- **Denúncias:** `created >= ... && created < ...` e `route_current.vehicle.type = ...` (sem filtro de situação: o relatório mostra as três), lendo `fields=id,status,expand.route_current` com `expand=route_current.user,route_current.vehicle`. A denúncia não tem autor: o motorista é o `user` da rota (nome e `role`, que o PDF e a tela mostram sob o nome), e o veículo vem pela rota. O app conta cada denúncia uma vez por situação, por veículo e por motorista, então os totais dos veículos e dos motoristas fecham com o geral.
- **Veículo inativo:** continua nos dois relatórios, com o aviso "Veículo inativo" (RB12).

Testes em `tests/extra-report-queries.test.js`: os campos devolvidos, o km por veículo e geral conferido em centésimos contra as rotas criadas e contra a lista do Histórico, as rotas encerrada e aberta fora, o km corrigido depois de aprovar uma denúncia, o período e o tipo, as contagens por situação, veículo e motorista, a combinação de período e tipo, o veículo inativo e o motorista que lê só o que é dele.

### Usuários (RB19)

A migração `1792705420_set_user_edit_rules.js` (I-11) define quem cria e quem edita `users`. Todas as regras começam com a condição de usuário ativo (RB18). Os campos são protegidos com `:changed`, então um formulário que devolve um valor igual ao salvo é aceito.

| Quem                       | Em quem            | Pode alterar                                          | Não pode alterar                                  |
| -------------------------- | ------------------ | ----------------------------------------------------- | ------------------------------------------------- |
| Qualquer usuário           | ele mesmo          | `photo` e a senha (com a senha antiga)                | `name`, `email`, `role`, `active`, `emailVisibility`, `verified` |
| Supervisor                 | motorista          | `name`, `photo`, `active` e a senha (sem a antiga)    | `email`, `role`, `emailVisibility`, `verified`    |
| Supervisor                 | outro supervisor   | nada                                                  | tudo                                              |
| Motorista                  | outro usuário      | nada                                                  | tudo                                              |

- **Criar:** só o supervisor, com `role = "motorista"` e sem `verified` ligado. Supervisores nascem no painel `/_/`, pelo superadmin, que também é o único que muda o cargo de alguém. Auto-cadastro não existe.
- **`manageRule`:** vale para o supervisor sobre um motorista que não seja ele mesmo. É ela que dispensa a senha antiga na redefinição. A senha do próprio supervisor continua pedindo a antiga. Trocar a senha invalida a sessão antiga do usuário.
- **Excluir:** só o supervisor, e só um `motorista` que não seja ele mesmo, pela migração `1792957049_set_user_delete_rule.js` (I-15). O supervisor nunca exclui outro supervisor (RB19). Motorista com registro vinculado não é excluído (RB18): as relações de `routes`, `fuels`, `oils` e `repairs` são obrigatórias e sem cascata, e `pb_hooks/users.pb.js` confere antes e responde `400` com `data.id.code = "user_has_records"` (vale também para o superuser). A denúncia não conta à parte, porque pendura numa rota. O caminho para quem tem registros é desativar.
- **E-mail:** o fluxo de troca de e-mail por link do PocketBase (`request-email-change`) responde `403` para todos, em `pb_hooks/users.pb.js`, porque contornaria a regra de edição.
- **Desativação com rota aberta (RB18):** o mesmo hook recusa `active` de `true` para `false` enquanto houver rota `aberta` do usuário, para qualquer requisição, superuser incluído. A resposta é `400` com `data.active.code = "user_has_open_route"`. Reativar não é afetado. O teste completo do fluxo, com a rota criada pelo app, é depois da I-21.

Testes em `tests/user-rules.test.js`.

### Usuário inativo (RB18)

A migração `1792611533_block_inactive_users.js` (I-07) bloqueia o usuário desativado em duas frentes:

- A `authRule` de `users` é `active = true`: o login de quem está inativo responde `403`, e só depois de a senha estar correta (com senha errada continua `400`, igual a um e-mail desconhecido). O `auth-refresh` também responde `403`.
- Toda regra não nula das tabelas acima ganha o prefixo `@request.auth.active = true && (...)`. É isso que corta uma sessão aberta antes da desativação: o token continua válido, mas nenhuma regra o aceita mais.

Com a regra falhando, a resposta depende da operação: listagem `200` com a lista vazia, visualização `404`, criação `400` e edição ou exclusão `403` ou `404`. Só o login e o `auth-refresh` respondem `403` de forma confiável, por isso o app confere a sessão com `auth-refresh` quando volta ao primeiro plano. Reativar o usuário devolve o acesso com o mesmo token. Testes em `tests/inactive-user.test.js`.

Antes de aplicar na produção, confira que os usuários existentes têm `active = true`: a migração tranca quem estiver como `false`.

## Dados de demonstração

`backend/seed/` tem o script `seed-demo.mjs`, que cria os dados de demonstração (usuários, veículos, rotas, denúncias e registros de seis meses) pelos fluxos reais do app, e apaga ou renova esses dados (`npm run seed`, `seed:clean`, `seed:reset` em `backend/`). O servidor ignora um `created` enviado, até do superuser (RNF05), então o script usa o hook temporário `seed/seed_backdate.pb.js`, que **fica fora de `pb_hooks` de propósito**: com `--auto-hook` o script o copia para `pb_hooks` só enquanto roda e o remove no fim (em produção, os hooks recarregam na hora). O hook só age em requisição de superuser com o campo `seed_created`. O script pede o e-mail e a senha do superuser, não grava nenhum dos dois, e só apaga os endereços exatos que cria. O plano e a receita estão em [docs/tcc/capturas/README.md](../docs/tcc/capturas/README.md). `DRY_RUN=1` só imprime.

Para dados de demonstração completos (7 usuários `nome.sobrenome@trace.com`, 8 veículos, rotas, denúncias e registros de seis meses, usados nas capturas de tela do TCC), rode em `backend/`: `npm run seed` (cria), `npm run seed:clean` (apaga só o que o script criou) ou `npm run seed:reset` (apaga e recria, com as datas a partir de hoje). O script passa pelos fluxos reais e usa um hook temporário (`seed/seed_backdate.pb.js`, só de superusuário, com o endpoint `POST /api/seed/backdate`) que ele mesmo copia para `pb_hooks`, espera o servidor carregar e remove ao terminar, mesmo com erro ou Ctrl+C. Num servidor remoto pede confirmação (`-- --yes` pula). Variáveis: `PB_URL`, `SU_EMAIL`, `SU_PASS`, `DEMO_PASSWORD`, `DEMO_DOMAIN` e `HOOKS_DIR`. O plano dos dados e o passo a passo estão em [docs/tcc/capturas/README.md](../docs/tcc/capturas/README.md).

## Atualizar a versão

Antes de subir a versão do PocketBase, leia as notas de release (<https://github.com/pocketbase/pocketbase/releases>). Mudanças na API de migrações ou de hooks quebram o que está em `pb_migrations` e `pb_hooks`. Depois de atualizar, atualize também a versão neste arquivo e no `CLAUDE.md`.

## Testes

Os testes de API ficam em `backend/tests` e rodam com Node 22.18 ou superior, sem instalar dependências. A versão mínima vem de `admin-list-queries.test.js`, que importa `frontend/src/services/segmentedList.ts` (o Node só executa `.ts` sem configuração a partir da 22.18); esse é o único ponto em que os testes do backend leem código do app:

```bash
cd backend && npm test
```

A cada execução, cada arquivo de teste sobe um PocketBase descartável (pasta temporária, porta livre, superadmin próprio) com cópias de `pb_migrations` e `pb_hooks`, faz requisições HTTP como um cliente qualquer e desliga tudo no fim. Os testes só falam com `127.0.0.1`, nunca com a produção, e não escrevem nada em `pb_migrations` nem em `pb_hooks`.

Na primeira execução o binário do PocketBase (a mesma versão da produção) é baixado para `backend/.pocketbase/`, ignorado pelo git, com conferência do SHA-256. Isso exige `unzip` e acesso à internet.

Para testar uma feature nova:

1. Crie `tests/<assunto>.test.js` e copie o começo de `tests/collections.test.js` (sobe a instância no `before` e a desliga no `after`).
2. Escreva um `test` por critério de aceite e por RB da issue, com o RB no nome.
3. Rode `npm test` e confira que o teste falha antes da implementação.
4. Implemente a migração ou o hook e rode de novo até passar.

Os helpers em `tests/helpers` cobrem o cliente HTTP, o login por coleção e as fábricas de dados (`createFactories`). Ao atualizar a versão do PocketBase, atualize também `POCKETBASE_VERSION` em `tests/helpers/binary.js`.
