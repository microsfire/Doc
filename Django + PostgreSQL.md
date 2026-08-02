# Configurando PostgreSQL em um Projeto Django

Este guia descreve como instalar o PostgreSQL, criar um banco de dados e um usuário com as permissões necessárias, configurar o Django para utilizá-lo e acessar o banco de dados via terminal.

---

# 1. Instalando o PostgreSQL

Atualize os pacotes do sistema:

```bash
sudo apt update
```

Instale o PostgreSQL e os pacotes adicionais:

```bash
sudo apt install postgresql postgresql-contrib
```

Verifique se o serviço está em execução:

```bash
sudo systemctl status postgresql
```

Caso não esteja iniciado:

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

---

# 2. Criando o Banco de Dados e o Usuário

Acesse o PostgreSQL como administrador:

```bash
sudo -u postgres psql
```

Crie um banco de dados:

```sql
CREATE DATABASE musicdb;
```

Crie um usuário:

```sql
CREATE USER musicuser WITH PASSWORD 'sua_senha';
```

Conceda privilégios sobre o banco:

```sql
GRANT ALL PRIVILEGES ON DATABASE musicdb TO musicuser;
```

Conecte-se ao banco recém-criado:

```sql
\c musicdb
```

Conceda permissões ao schema `public`:

```sql
GRANT ALL ON SCHEMA public TO musicuser;
```

Defina o usuário como proprietário do schema:

```sql
ALTER SCHEMA public OWNER TO musicuser;
```

Saia do PostgreSQL:

```sql
\q
```

---

# 3. Configurando o Django

Instale o driver do PostgreSQL:

```bash
pip install psycopg[binary]
```

> Também é possível utilizar `psycopg2-binary`, porém o `psycopg` (versão 3) é atualmente a opção recomendada.

No arquivo `settings.py`, substitua a configuração do SQLite por:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "musicdb",
        "USER": "musicuser",
        "PASSWORD": "sua_senha",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

---

# 4. Executando as Migrations

Crie todas as tabelas do Django:

```bash
python manage.py migrate
```

Caso ainda não exista um administrador:

```bash
python manage.py createsuperuser
```

Inicie o servidor:

```bash
python manage.py runserver
```

---

# 5. Acessando o Banco de Dados

Entre no PostgreSQL:

```bash
sudo -u postgres psql
```

Listar todos os bancos:

```sql
\l
```

Conectar a um banco:

```sql
\c musicdb
```

Listar todas as tabelas:

```sql
\dt
```

Descrever uma tabela:

```sql
\d nome_da_tabela
```

Visualizar registros:

```sql
SELECT * FROM nome_da_tabela;
```

Listar usuários:

```sql
\du
```

Listar schemas:

```sql
\dn+
```

Sair do PostgreSQL:

```sql
\q
```

---

# 6. Comandos Úteis

Verificar a versão do PostgreSQL:

```bash
psql --version
```

Verificar o status do serviço:

```bash
sudo systemctl status postgresql
```

Reiniciar o serviço:

```bash
sudo systemctl restart postgresql
```

Parar o serviço:

```bash
sudo systemctl stop postgresql
```

Iniciar o serviço:

```bash
sudo systemctl start postgresql
```

---

# Estrutura Recomendada para Produção

Evite armazenar credenciais diretamente no `settings.py`. Utilize variáveis de ambiente.

Arquivo `.env`:

```env
DB_NAME=musicdb
DB_USER=musicuser
DB_PASSWORD=sua_senha
DB_HOST=localhost
DB_PORT=5432
```

No `settings.py`:

```python
import os

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.getenv("DB_NAME"),
        "USER": os.getenv("DB_USER"),
        "PASSWORD": os.getenv("DB_PASSWORD"),
        "HOST": os.getenv("DB_HOST"),
        "PORT": os.getenv("DB_PORT"),
    }
}
```
