# Nginx Proxy Manager

Stack Docker Compose responsável pelo proxy reverso e gerenciamento de certificados SSL/TLS.

## Serviços

| Serviço | Imagem | Descrição | Portas (Host) |
| :--- | :--- | :--- | :--- |
| `nginx` | `jc21/nginx-proxy-manager:latest` | Proxy reverso e painel web de gerenciamento | `80`, `443`, `81` |
| `mariadb-nginx` | `jc21/mariadb-aria:latest` | Banco de dados utilizado pelo Nginx Proxy Manager | — |

## Rede

- **`nginx_rede`** (`bridge`): rede padrão da stack, utilizada também como rede externa por outros serviços do servidor para comunicação interna com o proxy reverso.

## Variáveis de Ambiente (`.env`)

Crie ou edite o arquivo `.env` na raiz do projeto com as seguintes variáveis antes de subir os containers:

| Variável | Descrição | Exemplo |
| :--- | :--- | :--- |
| `DB_MYSQL_HOST` | Host do banco MariaDB para o Nginx Proxy Manager | `mariadb-nginx` |
| `DB_MYSQL_PORT` | Porta do MariaDB | `3306` |
| `DB_MYSQL_USER` | Usuário do banco para o Nginx Proxy Manager | `npm` |
| `DB_MYSQL_PASSWORD` | Senha do usuário do banco | `sua_senha_segura` |
| `DB_MYSQL_NAME` | Nome do banco de dados | `npm_db` |
| `MYSQL_ROOT_PASSWORD` | Senha de `root` do MariaDB | `sua_senha_root` |
| `MYSQL_DATABASE` | Nome do banco inicializado no MariaDB | `npm_db` |
| `MYSQL_USER` | Usuário criado no MariaDB | `npm` |
| `MYSQL_PASSWORD` | Senha do usuário criado no MariaDB | `sua_senha_segura` |

> **Observação:** `DB_MYSQL_USER`, `DB_MYSQL_PASSWORD` e `DB_MYSQL_NAME` devem corresponder exatamente a `MYSQL_USER`, `MYSQL_PASSWORD` e `MYSQL_DATABASE`.

## Persistência de Dados

Os dados persistentes são armazenados localmente nos seguintes diretórios:

- `./data` — Configurações e dados do Nginx Proxy Manager
- `./letsencrypt` — Certificados SSL/TLS emitidos pelo Let's Encrypt
- `./mysql` — Arquivos do banco de dados MariaDB

## Como Executar

Subir os serviços em segundo plano:

```bash
docker compose up -d
```

Verificar o status e a saúde dos containers:

```bash
docker compose ps
```

Acompanhar os logs:

```bash
docker compose logs -f
```

Atualizar as imagens e recriar os containers:

```bash
docker compose pull && docker compose up -d
```
