# WordPress (Docker Compose)

Ambiente multi-contentor com **WordPress**, **MySQL** e **phpMyAdmin**, configurado com o ficheiro `docker-compose.yml` e com o site do CV.

## Acessos e portas
- **WordPress (site):** `http://localhost` (porta `80`)
- **Consola de administração (`wp-admin`):** `http://localhost/wp-admin/`
- **phpMyAdmin:** `http://localhost:8081/`

## Credenciais
- **wp-admin (utilizador):** `LETI-129785-Guilherme`
- **wp-admin (password):** `97n0fhty&fb^(2lG%7`
- **Base de dados (MySQL):** `wordpress` (host interno: `db`)

## Estrutura do repositório
- `docker-compose.yml`: definição dos serviços (`db`, `phpmyadmin`, `wordpress`), rede `back` e volume `db_data`
- `db/backup.sql`: dump da base de dados (`mysqldump`)
- `wp-content/`: temas, plugins e uploads (incluindo o conteúdo do CV)
- `README.md`: documentação de acesso e configuração

## Como executar localmente
1. Garante que existe o ficheiro `.env` na mesma pasta com as variáveis esperadas pelo `docker-compose.yml` (`MYSQL_ROOT_PASSWORD`, `MYSQL_USER`, `MYSQL_PASSWORD`).
2. Na pasta do projeto, executa:
   ```bash
   docker compose up -d
