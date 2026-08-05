# Instalação do Docker no Debian

Este guia mostra como instalar o Docker Engine utilizando o repositório oficial do Docker no Debian.

> **Requisitos**
>
> - Debian 11 (Bullseye) ou superior.
> - Usuário com privilégios `sudo`.
> - Conexão com a internet.

---

# 1. Atualizar os pacotes do sistema

```bash
sudo apt-get update
```

Atualiza a lista de pacotes disponíveis nos repositórios configurados no sistema.

> Sempre execute este comando antes de instalar novos programas.

---

# 2. Instalar dependências

```bash
sudo apt-get install -y ca-certificates curl gnupg lsb-release
```

Instala pacotes necessários para adicionar o repositório oficial do Docker.

### O que cada pacote faz

| Pacote | Função |
|---------|--------|
| `ca-certificates` | Permite validar certificados SSL/TLS durante downloads HTTPS. |
| `curl` | Ferramenta utilizada para baixar arquivos da internet. |
| `gnupg` | Utilizado para importar e validar chaves GPG dos repositórios. |
| `lsb-release` | Identifica automaticamente a versão do Debian instalada. |

A opção:

```bash
-y
```

aceita automaticamente todas as confirmações da instalação.

---

# 3. Criar o diretório das chaves GPG

```bash
sudo mkdir -p /etc/apt/keyrings
```

Cria o diretório onde serão armazenadas as chaves criptográficas dos repositórios.

A opção:

```bash
-p
```

significa:

- cria o diretório caso não exista;
- não gera erro caso ele já exista.

---

# 4. Baixar a chave oficial do Docker

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Este comando faz duas operações:

### 1º

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg
```

Baixa a chave pública oficial do Docker.

Parâmetros utilizados:

| Opção | Significado |
|--------|-------------|
| `-f` | Falha caso o download retorne erro HTTP. |
| `-s` | Executa em modo silencioso. |
| `-S` | Exibe o erro caso ocorra. |
| `-L` | Segue redirecionamentos automaticamente. |

### 2º

```bash
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Converte a chave para o formato binário utilizado pelo APT e salva em:

```
/etc/apt/keyrings/docker.gpg
```

---

# 5. Dar permissão de leitura para a chave

```bash
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

Permite que todos os usuários possam ler a chave GPG.

A permissão correta evita erros durante o uso do APT.

---

# 6. Adicionar o repositório oficial do Docker

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Este comando cria automaticamente o arquivo:

```
/etc/apt/sources.list.d/docker.list
```

Ele informa ao APT onde encontrar os pacotes oficiais do Docker.

### Explicação

#### Arquitetura

```bash
$(dpkg --print-architecture)
```

Retorna a arquitetura do sistema.

Exemplo:

```
amd64
```

ou

```
arm64
```

---

#### Versão do Debian

```bash
$(lsb_release -cs)
```

Retorna o codinome da distribuição.

Exemplo:

```
bullseye
bookworm
```

---

#### tee

```bash
sudo tee
```

Grava o conteúdo no arquivo com permissões de administrador.

---

#### Redirecionamento

```bash
> /dev/null
```

Descarta a saída do comando, deixando o terminal mais limpo.

---

# 7. Atualizar novamente os repositórios

```bash
sudo apt-get update
```

Agora o sistema passa a reconhecer os pacotes disponíveis no repositório oficial do Docker.

---

# 8. Instalar o Docker

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Pacotes instalados:

| Pacote | Função |
|---------|--------|
| `docker-ce` | Docker Engine. |
| `docker-ce-cli` | Interface de linha de comando do Docker. |
| `containerd.io` | Runtime responsável por executar containers. |
| `docker-buildx-plugin` | Build avançado de imagens Docker. |
| `docker-compose-plugin` | Docker Compose integrado ao Docker CLI. |

---

# 9. Habilitar o Docker na inicialização

```bash
sudo systemctl enable docker
```

Configura o Docker para iniciar automaticamente sempre que o sistema for ligado.

---

# 10. Iniciar o serviço

```bash
sudo systemctl start docker
```

Inicia imediatamente o serviço do Docker.

---

# 11. Verificar o status

```bash
sudo systemctl status docker
```

Exibe informações sobre o serviço.

Se tudo estiver correto deverá aparecer algo semelhante a:

```
Active: active (running)
```

Pressione:

```
q
```

para sair da tela.

---

# 12. Verificar a instalação

```bash
docker version
```

Mostra as versões do cliente e do servidor Docker.

Exemplo:

```
Client:
 Version: xx.xx

Server:
 Engine:
 Version: xx.xx
```

---

# 13. Executar o container de teste

```bash
docker run --rm hello-world
```

Baixa automaticamente a imagem **hello-world** e executa um container de teste.

Se tudo estiver funcionando aparecerá uma mensagem semelhante a:

```
Hello from Docker!
```

A opção:

```bash
--rm
```

remove automaticamente o container após sua execução.

---

# 14. Executar Docker sem usar sudo

Adicionar o usuário ao grupo Docker:

```bash
sudo usermod -aG docker $USER
```

Explicação:

| Opção | Significado |
|--------|-------------|
| `-a` | Adiciona ao grupo existente. |
| `-G` | Grupo que será adicionado. |

`$USER` representa o usuário atualmente logado.

---

Aplicar a alteração sem reiniciar a sessão:

```bash
newgrp docker
```

Agora já é possível executar:

```bash
docker ps
```

sem utilizar `sudo`.

---

# 15. Verificar se a chave foi criada

```bash
ls -l /etc/apt/keyrings/docker.gpg
```

Deve retornar algo semelhante a:

```
-rw-r--r-- root root ...
```

---

# 16. Verificar o repositório

```bash
cat /etc/apt/sources.list.d/docker.list
```

A saída deve ser semelhante a:

```text
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable
```

---

# Confirmar a instalação

Verifique a versão do Docker:

```bash
docker --version
```

Verifique a versão do Compose:

```bash
docker compose version
```

Liste os containers em execução:

```bash
docker ps
```

Liste todas as imagens:

```bash
docker images
```

---

# Comandos úteis

Atualizar imagens:

```bash
docker pull nome_da_imagem
```

Listar todos os containers:

```bash
docker ps -a
```

Parar um container:

```bash
docker stop CONTAINER_ID
```

Remover um container:

```bash
docker rm CONTAINER_ID
```

Remover uma imagem:

```bash
docker rmi IMAGE_ID
```

Ver informações do Docker:

```bash
docker info
```

---

# Referências

- Documentação oficial do Docker:
  https://docs.docker.com/engine/install/debian/

- Docker Hub:
  https://hub.docker.com/

