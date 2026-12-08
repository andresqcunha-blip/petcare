# PetCare · API REST em PHP puro

API para cadastro de tutores e pets da clínica veterinária PetCare.
PHP puro (PDO) + MySQL, respostas em JSON e autenticação por token Bearer.

**Grupo:** _(André Silva Queiroz)_

## Login de teste para o professor

| Campo | Valor |
|-------|-------|
| E-mail | `professor@petcare.com` |
| Senha  | `petcare123` |

## Como rodar

1. Copie a pasta `petcare/` para `htdocs` (XAMPP) ou `www` (WAMP), de modo que a API responda em `http://localhost/petcare/`.
2. Crie o banco (apaga e recria tudo do zero):
   ```
   mysql -u root -p < banco.sql
   ```
3. Se o seu MySQL tiver usuário ou senha diferentes de `root` / (vazia), ajuste o `config.php`.
4. Ative o `mod_rewrite` do Apache e permita `AllowOverride All` na pasta, para o `.htaccess` funcionar.

## Estrutura

| Arquivo | Função |
|---------|--------|
| `banco.sql` | Cria o banco `petcare`, as 4 tabelas e os dados de exemplo |
| `index.php` | Roteador, validações e todas as rotas |
| `config.php` | Dados de conexão com o MySQL |
| `.htaccess` | Envia toda requisição ao `index.php` e repassa o cabeçalho `Authorization` |

## Banco de dados

- **tutores**: `id`, `nome` (NOT NULL), `telefone` (NOT NULL), `email` (NOT NULL, UNIQUE)
- **pets**: `id`, `nome`, `especie` (ENUM), `raca` (aceita NULL), `data_nascimento`, `peso_kg`, `tutor_id` (FK para `tutores`)
- **usuarios**: `id`, `nome`, `email` (UNIQUE), `senha_hash` (a senha nunca é gravada em texto puro: usamos `password_hash`)
- **tokens**: `id`, `usuario_id` (FK para `usuarios`, `ON DELETE CASCADE`), `token` (UNIQUE), `expira_em`

Dados de exemplo: 6 tutores, 12 pets (Mariana tem 3 pets, Carlos 2, Beatriz 2, Rafael 2, Tiago 2) e 1 usuário.

O banco usa só MySQL padrão e tipos simples, então pode ser reaproveitado no Trabalho 2 (FastAPI).

### O que acontece com os pets quando um tutor é excluído

**Decisão: impedir a exclusão** (`ON DELETE RESTRICT`). A API responde `409` com uma mensagem informando quantos pets o tutor ainda tem.

Justificativa:

- O pet tem histórico de atendimento. Apagar um tutor por engano e perder junto todos os animais dele seria uma perda de dados difícil de desfazer.
- Exige uma decisão consciente da recepção: excluir ou transferir os pets antes.
- O `RESTRICT` no banco é a rede de segurança: mesmo que alguém acesse o banco sem passar pela API, a regra continua valendo.

## Autenticação

1. `POST /login` com e-mail e senha devolve um token (válido por 2 horas, configurável em `config.php`).
2. As rotas protegidas exigem o cabeçalho `Authorization: Bearer <token>`.
3. `POST /logout` apaga o token do banco; depois disso ele deixa de funcionar.

## Rotas

Base: `http://localhost/petcare/`. Erros: `{"detail": "mensagem"}`; no `422`, `detail` é a **lista** de erros de validação.

| Método | Rota | Token | Sucesso | Erros |
|--------|------|:-----:|---------|-------|
| POST | `/login` | não | 200 com o token | 401, 422 |
| POST | `/logout` | sim | 204 | 401 |
| GET | `/tutores` | não | 200 `{total, tutores}` | |
| GET | `/tutores/{id}` | não | 200 | 404 |
| GET | `/tutores/{id}/pets` | não | 200 `{tutor_id, total, pets}` | 404 |
| POST | `/tutores` | sim | 201 `{id}` | 401, 409, 422 |
| PUT | `/tutores/{id}` | sim | 200 com o tutor | 401, 404, 409, 422 |
| DELETE | `/tutores/{id}` | sim | 204 | 401, 404, 409 (tem pets) |
| GET | `/pets` (`?especie=gato`) | não | 200 `{total, pets}` | |
| GET | `/pets/{id}` | não | 200 com `tutor_nome` (JOIN) | 404 |
| POST | `/pets` | sim | 201 `{id}` | 401, 422 |
| PUT | `/pets/{id}` | sim | 200 com o pet | 401, 404, 422 |
| DELETE | `/pets/{id}` | sim | 204 | 401, 404 |
| qualquer outra | | | | 404 `Rota não encontrada` |

Observações:

- `PUT` substitui o registro inteiro: envie todos os campos, como no `POST`.
- Quando uma rota tem token e também `404`, a autenticação é verificada primeiro (sem token, sempre `401`).

### Validações (422)

- **Tutor:** `nome` de 2 a 100 caracteres; `telefone` obrigatório (até 20); `email` válido.
- **Pet:** `nome` de 2 a 60; `especie` em `cachorro`, `gato`, `ave`, `roedor`, `outro`; `peso_kg` maior que 0 e até 200; `data_nascimento` no formato `AAAA-MM-DD`, existente e não futura; `tutor_id` de um tutor que existe; `raca` opcional.

## Exemplos com curl

```bash
# Login
curl -X POST http://localhost/petcare/login \
  -H "Content-Type: application/json" \
  -d '{"email":"professor@petcare.com","senha":"petcare123"}'

# Consultas públicas
curl http://localhost/petcare/tutores
curl "http://localhost/petcare/pets?especie=gato"
curl http://localhost/petcare/pets/1
curl http://localhost/petcare/tutores/1/pets

# Criar tutor (troque SEU_TOKEN pelo token do login)
curl -X POST http://localhost/petcare/tutores \
  -H "Authorization: Bearer SEU_TOKEN" -H "Content-Type: application/json" \
  -d '{"nome":"Ana Paula","telefone":"(61) 99999-0000","email":"ana@email.com"}'

# Criar pet
curl -X POST http://localhost/petcare/pets \
  -H "Authorization: Bearer SEU_TOKEN" -H "Content-Type: application/json" \
  -d '{"nome":"Toby","especie":"cachorro","raca":"Golden","data_nascimento":"2022-05-10","peso_kg":25.5,"tutor_id":1}'

# Excluir tutor que ainda tem pets -> 409
curl -i -X DELETE http://localhost/petcare/tutores/1 -H "Authorization: Bearer SEU_TOKEN"

# Logout
curl -i -X POST http://localhost/petcare/logout -H "Authorization: Bearer SEU_TOKEN"
```
#
