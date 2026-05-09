<!-- markdownlint-disable MD041 -->
<!-- markdownlint-disable-next-line MD033 -->
<div align="center">
  <!-- markdownlint-disable-next-line MD033 -->
  <img src="src/views/assets/gowa.svg" alt="Logo GoWA" width="200" height="200">

## Golang WhatsApp - Construído em Go para uso eficiente de memória

</div>

[![smithery badge](https://smithery.ai/badge/@samihalawa/whatsapp-go-mcp)](https://smithery.ai/server/@samihalawa/whatsapp-go-mcp)
[![Patreon](https://img.shields.io/badge/Support%20on-Patreon-orange.svg)](https://www.patreon.com/c/aldinokemal)
**Se você usa esta ferramenta para gerar renda, considere apoiar o desenvolvimento tornando-se membro no Patreon!**
Seu apoio ajuda a manter a biblioteca ativa e recebendo atualizações frequentes!
___

![release version](https://img.shields.io/github/v/release/aldinokemal/go-whatsapp-web-multidevice)
![Build Image](https://github.com/aldinokemal/go-whatsapp-web-multidevice/actions/workflows/build-docker-image.yaml/badge.svg)
![Binary Release](https://github.com/aldinokemal/go-whatsapp-web-multidevice/actions/workflows/release.yml/badge.svg)

## Suporte às arquiteturas `ARM` e `AMD`, com suporte a `MCP`

Download:

- [Release](https://github.com/aldinokemal/go-whatsapp-web-multidevice/releases/latest)
- [Docker Hub](https://hub.docker.com/r/aldinokemal2104/go-whatsapp-web-multidevice/tags)
- [GitHub Container Registry](https://github.com/aldinokemal/go-whatsapp-web-multidevice/pkgs/container/go-whatsapp-web-multidevice)

## Suporte ao pacote n8n (n8n.io)

- [Pacote n8n](https://www.npmjs.com/package/@aldinokemal2104/n8n-nodes-gowa)
- Vá em Settings -> Community Nodes -> informe `@aldinokemal2104/n8n-nodes-gowa` -> Install

## Mudanças importantes

- `v6`
  - No modo REST, você precisa executar `<binary> rest` em vez de `<binary>`
    - por exemplo: `./whatsapp rest` em vez de ~~./whatsapp~~
  - No modo MCP, você precisa executar `<binary> mcp`
    - por exemplo: `./whatsapp mcp`
- `v7`
  - A partir da versão 7.x usamos goreleaser para gerar o binário, então você pode baixar o binário
    em [release](https://github.com/aldinokemal/go-whatsapp-web-multidevice/releases/latest)

## Recursos

- Envie mensagens do WhatsApp via API HTTP; veja [docs/openapi.yml](./docs/openapi.yaml) para mais detalhes
- **Suporte a servidor MCP (Model Context Protocol)** - integre com agentes e ferramentas de IA usando um protocolo padronizado
- Mencione alguém
  - `@phoneNumber`
  - exemplo: `Hello @628974812XXXX, @628974812XXXX`
- Publique status no WhatsApp
- Comprima imagens antes do envio
- Comprima vídeos antes do envio
- Altere o nome do sistema operacional para o nome do seu app (nome do dispositivo ao conectar pelo celular)
  - `--os=Chrome` ou `--os=MyApplication`
- Basic Auth (permite múltiplas credenciais)
  - `--basic-auth=kemal:secret,toni:password,userName:secretPassword`, ou de forma resumida
  - `-b=kemal:secret,toni:password,userName:secretPassword`
- Suporte a implantação em subcaminho
  - `--base-path="/gowa"` (permite implantar sob um caminho específico como `/gowa/sub/path`)
- Porta configurável e modo debug
  - `--port 8000`
  - `--debug true`
- Resposta automática
  - `--autoreply="Don't reply this message"`
- Marcação automática de mensagens recebidas como lidas
  - `--auto-mark-read=true` (marca automaticamente mensagens recebidas como lidas)
- Webhook para mensagens recebidas
  - `--webhook="http://yourwebhook.site/handler"`, ou de forma resumida
  - `-w="http://yourwebhook.site/handler"`
  - para mais detalhes, veja [Webhook Payload Documentation](./docs/webhook-payload.md)
- Segredo do webhook
  Nosso webhook é enviado com um cabeçalho HMAC e uma chave padrão sha256 `secret`.

  Você pode alterar isso usando a opção abaixo:
  - `--webhook-secret="secret"`
- **Documentação do payload do webhook**
  Para esquemas detalhados do payload, implementação de segurança e exemplos de integração,
  consulte [Webhook Payload Documentation](./docs/webhook-payload.md)

## Configuração

Você pode configurar a aplicação usando flags de linha de comando (mostradas acima) ou variáveis de ambiente. A configuração
pode ser definida de três maneiras (em ordem de prioridade):

1. Flags de linha de comando (maior prioridade)
2. Variáveis de ambiente
3. Arquivo `.env` (menor prioridade)

### Variáveis de ambiente

Você pode configurar a aplicação usando variáveis de ambiente. A configuração pode ser definida de três maneiras (em ordem de
prioridade):

1. Flags de linha de comando (maior prioridade)
2. Variáveis de ambiente
3. Arquivo `.env` (menor prioridade)

Para usar variáveis de ambiente:

1. Copie `.env.example` para `.env` na raiz do projeto (`cp src/.env.example src/.env`)
2. Ajuste os valores em `.env` conforme sua necessidade
3. Ou defina as mesmas variáveis como variáveis de ambiente do sistema

#### Variáveis de ambiente disponíveis

| Variável                      | Descrição                                    | Padrão                                       | Exemplo                                     |
|------------------------------|----------------------------------------------|----------------------------------------------|---------------------------------------------|
| `APP_PORT`                    | Porta da aplicação                           | `3000`                                       | `APP_PORT=8080`                             |
| `APP_DEBUG`                   | Habilita logs de depuração                   | `false`                                      | `APP_DEBUG=true`                            |
| `APP_OS`                      | Nome do sistema operacional (nome do dispositivo no WhatsApp) | `Chrome`                          | `APP_OS=MyApp`                              |
| `APP_BASIC_AUTH`              | Credenciais de autenticação básica           | -                                            | `APP_BASIC_AUTH=user1:pass1,user2:pass2`    |
| `APP_BASE_PATH`               | Caminho base para implantação em subcaminho  | -                                            | `APP_BASE_PATH=/gowa`                       |
| `DB_URI`                      | URI de conexão com o banco de dados          | `file:storages/whatsapp.db?_foreign_keys=on` | `DB_URI=postgres://user:pass@host/db`       |
| `WHATSAPP_AUTO_REPLY`         | Mensagem de resposta automática              | -                                            | `WHATSAPP_AUTO_REPLY="Auto reply message"`  |
| `WHATSAPP_AUTO_MARK_READ`     | Marca automaticamente mensagens recebidas como lidas | `false`                               | `WHATSAPP_AUTO_MARK_READ=true`              |
| `WHATSAPP_WEBHOOK`            | URL(s) de webhook para eventos (separadas por vírgula) | -                                     | `WHATSAPP_WEBHOOK=https://webhook.site/xxx` |
| `WHATSAPP_WEBHOOK_SECRET`     | Segredo do webhook para validação            | `secret`                                     | `WHATSAPP_WEBHOOK_SECRET=super-secret-key`  |
| `WHATSAPP_ACCOUNT_VALIDATION` | Habilita validação de conta                  | `true`                                       | `WHATSAPP_ACCOUNT_VALIDATION=false`         |
| `WHATSAPP_CHAT_STORAGE`       | Habilita armazenamento de chats              | `true`                                       | `WHATSAPP_CHAT_STORAGE=false`               |

Observação: flags de linha de comando substituem qualquer valor definido em variáveis de ambiente ou no arquivo `.env`.

- Para mais comandos, execute `./whatsapp --help`

## Requisitos

### Requisitos do sistema

- **Go 1.24.0 ou superior** (para compilar a partir do código-fonte)
- **FFmpeg** (para processamento de mídia)

### Plataformas suportadas

- Linux (x86_64, ARM64)
- macOS (Intel, Apple Silicon)
- Windows (x86_64) - recomenda-se WSL

### Dependências (sem Docker)

- Mac OS:
  - `brew install ffmpeg`
  - `export CGO_CFLAGS_ALLOW="-Xpreprocessor"`
- Linux:
  - `sudo apt update`
  - `sudo apt install ffmpeg`
- Windows (não recomendado, prefira usar [WSL](https://docs.microsoft.com/en-us/windows/wsl/install)):
  - instale o ffmpeg, [baixe aqui](https://www.ffmpeg.org/download.html#build-windows)
  - adicione o ffmpeg à [variável de ambiente](https://www.google.com/search?q=windows+add+to+environment+path)

## Como usar

### Básico

1. Clone este repositório: `git clone https://github.com/aldinokemal/go-whatsapp-web-multidevice`
2. Abra a pasta clonada no terminal.
3. execute `cd src`
4. execute `go run . rest` (modo REST API)
5. Abra `http://localhost:3000`

### Docker (você não precisa instalar as dependências manualmente)

1. Clone este repositório: `git clone https://github.com/aldinokemal/go-whatsapp-web-multidevice`
2. Abra a pasta clonada no terminal.
3. execute `docker-compose up -d --build`
4. abra `http://localhost:3000`

### Gere seu próprio binário

1. Clone este repositório `git clone https://github.com/aldinokemal/go-whatsapp-web-multidevice`
2. Abra a pasta clonada no terminal.
3. execute `cd src`
4. execute
    1. Linux e MacOS: `go build -o whatsapp`
    2. Windows (CMD / PowerShell): `go build -o whatsapp.exe`
5. execute
    1. Linux e MacOS: `./whatsapp rest` (modo REST API)
        1. execute `./whatsapp --help` para ver mais flags
    2. Windows: `.\whatsapp.exe rest` (modo REST API)
        1. execute `.\whatsapp.exe --help` para ver mais flags
6. abra `http://localhost:3000` no navegador

### Servidor MCP (Model Context Protocol)

Esta aplicação também pode rodar como servidor MCP, permitindo que agentes e ferramentas de IA interajam com o WhatsApp
por meio de um protocolo padronizado.

1. Clone este repositório `git clone https://github.com/aldinokemal/go-whatsapp-web-multidevice`
2. Abra a pasta clonada no terminal.
3. execute `cd src`
4. execute `go run . mcp` ou gere o binário e rode `./whatsapp mcp`
5. O servidor MCP será iniciado em `http://localhost:8080` por padrão

#### Opções do servidor MCP

- `--host localhost` - define o host do servidor MCP (padrão: localhost)
- `--port 8080` - define a porta do servidor MCP (padrão: 8080)

#### Ferramentas MCP disponíveis

- `whatsapp_send_text` - Envia mensagens de texto
- `whatsapp_send_contact` - Envia cartões de contato
- `whatsapp_send_link` - Envia links com legenda
- `whatsapp_send_location` - Envia coordenadas de localização

#### Endpoints MCP

- Endpoint SSE: `http://localhost:8080/sse`
- Endpoint de mensagens: `http://localhost:8080/message`

### Configuração do MCP

Certifique-se de que o servidor MCP está em execução: `./whatsapp mcp`

Para ferramentas de IA que suportam MCP com SSE (como o Cursor), adicione esta configuração:

```json
{
  "mcpServers": {
    "whatsapp": {
      "url": "http://localhost:8080/sse"
    }
  }
}
```

### Modo de produção REST (Docker)

Usando Docker Hub:
```bash
docker run --detach --publish=3000:3000 --name=whatsapp --restart=always --volume=$(docker volume create --name=whatsapp):/app/storages aldinokemal2104/go-whatsapp-web-multidevice rest --autoreply="Dont't reply this message please"
```

Usando GitHub Container Registry:
```bash
docker run --detach --publish=3000:3000 --name=whatsapp --restart=always --volume=$(docker volume create --name=whatsapp):/app/storages ghcr.io/aldinokemal/go-whatsapp-web-multidevice rest --autoreply="Dont't reply this message please"
```

### Modo de produção REST (docker compose)

Crie um arquivo `docker-compose.yml` com a configuração abaixo:

Usando Docker Hub:

```yml
services:
  whatsapp:
    image: aldinokemal2104/go-whatsapp-web-multidevice
    container_name: whatsapp
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - whatsapp:/app/storages
    command:
      - rest
      - --basic-auth=admin:admin
      - --port=3000
      - --debug=true
      - --os=Chrome
      - --account-validation=false

volumes:
  whatsapp:
```

Usando GitHub Container Registry:

```yml
services:
  whatsapp:
    image: ghcr.io/aldinokemal/go-whatsapp-web-multidevice
    container_name: whatsapp
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - whatsapp:/app/storages
    command:
      - rest
      - --basic-auth=admin:admin
      - --port=3000
      - --debug=true
      - --os=Chrome
      - --account-validation=false

volumes:
  whatsapp:
```

ou com arquivo de ambiente (Docker Hub):

```yml
services:
  whatsapp:
    image: aldinokemal2104/go-whatsapp-web-multidevice
    container_name: whatsapp
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - whatsapp:/app/storages
    environment:
      - APP_BASIC_AUTH=admin:admin
      - APP_PORT=3000
      - APP_DEBUG=true
      - APP_OS=Chrome
      - APP_ACCOUNT_VALIDATION=false

volumes:
  whatsapp:
```

ou com arquivo de ambiente (GitHub Container Registry):

```yml
services:
  whatsapp:
    image: ghcr.io/aldinokemal/go-whatsapp-web-multidevice
    container_name: whatsapp
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - whatsapp:/app/storages
    environment:
      - APP_BASIC_AUTH=admin:admin
      - APP_PORT=3000
      - APP_DEBUG=true
      - APP_OS=Chrome
      - APP_ACCOUNT_VALIDATION=false

volumes:
  whatsapp:
```

### Modo de produção (binário)

- baixe o binário em [release](https://github.com/aldinokemal/go-whatsapp-web-multidevice/releases)

Você pode fazer um fork ou editar este código-fonte!

## API atual

### API MCP (Model Context Protocol)

- O servidor MCP fornece ferramentas padronizadas para agentes de IA interagirem com o WhatsApp
- Suporta transporte via Server-Sent Events (SSE)
- Ferramentas disponíveis: `whatsapp_send_text`, `whatsapp_send_contact`, `whatsapp_send_link`, `whatsapp_send_location`
- Compatível com ferramentas e agentes de IA habilitados para MCP

### API HTTP REST

- [Documento de especificação da API](https://bump.sh/aldinokemal/doc/go-whatsapp-web-multidevice).
- Veja [docs/openapi.yml](./docs/openapi.yaml) para especificações detalhadas da API.
- Use [SwaggerEditor](https://editor.swagger.io) para visualizar a API.
- Gere clientes HTTP usando [openapi-generator](https://openapi-generator.tech/#try).

| Recurso | Menu                                   | Método | URL                                 |
|---------|----------------------------------------|--------|-------------------------------------|
| ✅       | Login com QR Code                      | GET    | /app/login                          |
| ✅       | Login com código de pareamento         | GET    | /app/login-with-code                |
| ✅       | Logout                                 | GET    | /app/logout                         |
| ✅       | Reconectar                             | GET    | /app/reconnect                      |
| ✅       | Dispositivos                           | GET    | /app/devices                        |
| ✅       | Informações do usuário                 | GET    | /user/info                          |
| ✅       | Avatar do usuário                      | GET    | /user/avatar                        |
| ✅       | Alterar avatar do usuário              | POST   | /user/avatar                        |
| ✅       | Alterar push name do usuário           | POST   | /user/pushname                      |
| ✅       | Meus grupos                            | GET    | /user/my/groups                     |
| ✅       | Minhas newsletters                     | GET    | /user/my/newsletters                |
| ✅       | Minhas configurações de privacidade    | GET    | /user/my/privacy                    |
| ✅       | Meus contatos                          | GET    | /user/my/contacts                   |
| ✅       | Verificar usuário                      | GET    | /user/check                         |
| ✅       | Perfil comercial do usuário            | GET    | /user/business-profile              |
| ✅       | Enviar mensagem                        | POST   | /send/message                       |
| ✅       | Enviar imagem                          | POST   | /send/image                         |
| ✅       | Enviar áudio                           | POST   | /send/audio                         |
| ✅       | Enviar arquivo                         | POST   | /send/file                          |
| ✅       | Enviar vídeo                           | POST   | /send/video                         |
| ✅       | Enviar contato                         | POST   | /send/contact                       |
| ✅       | Enviar link                            | POST   | /send/link                          |
| ✅       | Enviar localização                     | POST   | /send/location                      |
| ✅       | Enviar enquete / voto                  | POST   | /send/poll                          |
| ✅       | Enviar presença                        | POST   | /send/presence                      |
| ✅       | Enviar presença no chat (digitando)    | POST   | /send/chat-presence                 |
| ✅       | Revogar mensagem                       | POST   | /message/:message_id/revoke         |
| ✅       | Reagir à mensagem                      | POST   | /message/:message_id/reaction       |
| ✅       | Excluir mensagem                       | POST   | /message/:message_id/delete         |
| ✅       | Editar mensagem                        | POST   | /message/:message_id/update         |
| ✅       | Marcar mensagem como lida (DM)         | POST   | /message/:message_id/read           |
| ✅       | Favoritar mensagem                     | POST   | /message/:message_id/star           |
| ✅       | Remover favorito da mensagem           | POST   | /message/:message_id/unstar         |
| ✅       | Entrar em grupo por link               | POST   | /group/join-with-link               |
| ✅       | Informações do grupo por link          | GET    | /group/info-from-link               |
| ✅       | Informações do grupo                   | GET    | /group/info                         |
| ✅       | Sair do grupo                          | POST   | /group/leave                        |
| ✅       | Criar grupo                            | POST   | /group                              |
| ✅       | Adicionar participantes ao grupo       | POST   | /group/participants                 |
| ✅       | Remover participante do grupo          | POST   | /group/participants/remove          |
| ✅       | Promover participante no grupo         | POST   | /group/participants/promote         |
| ✅       | Rebaixar participante no grupo         | POST   | /group/participants/demote          |
| ✅       | Listar solicitações de participantes   | GET    | /group/participant-requests         |
| ✅       | Aprovar solicitação de participante    | POST   | /group/participant-requests/approve |
| ✅       | Rejeitar solicitação de participante   | POST   | /group/participant-requests/reject  |
| ✅       | Definir foto do grupo                  | POST   | /group/photo                        |
| ✅       | Definir nome do grupo                  | POST   | /group/name                         |
| ✅       | Definir grupo como bloqueado           | POST   | /group/locked                       |
| ✅       | Definir modo anúncio do grupo          | POST   | /group/announce                     |
| ✅       | Definir tópico do grupo                | POST   | /group/topic                        |
| ✅       | Obter link de convite do grupo         | GET    | /group/invite-link                  |
| ✅       | Deixar de seguir newsletter            | POST   | /newsletter/unfollow                |
| ✅       | Obter lista de chats                   | GET    | /chats                              |
| ✅       | Obter mensagens do chat                | GET    | /chat/:chat_jid/messages            |
| ✅       | Rotular chat                           | POST   | /chat/:chat_jid/label               |
| ✅       | Fixar chat                             | POST   | /chat/:chat_jid/pin                 |

```txt
✅ = Disponível
❌ = Ainda não disponível
```

## Interface do usuário

### Interface MCP

- Configuração do MCP (testado no Cursor)
  ![Setup MCP](https://i.ibb.co/vCg4zNWt/mcpsetup.png)
- Teste do MCP
  ![Test MCP](https://i.ibb.co/B2LX38DW/mcptest.png)
- MCP configurado com sucesso
  ![Success MCP](https://i.ibb.co/1fCx0Myc/mcpsuccess.png)

### Interface HTTP REST API

| Descrição                  | Imagem                                                        |
|---------------------------|---------------------------------------------------------------|
| Página inicial            | ![Homepage](./gallery/homepage.png)                           |
| Login                     | ![Login](./gallery/login.png)                                 |
| Login com código          | ![Login With Code](./gallery/login-with-code.png)             |
| Enviar mensagem           | ![Send Message](./gallery/send-message.png)                   |
| Enviar imagem             | ![Send Image](./gallery/send-image.png)                       |
| Enviar arquivo            | ![Send File](./gallery/send-file.png)                         |
| Enviar vídeo              | ![Send Video](./gallery/send-video.png)                       |
| Enviar contato            | ![Send Contact](./gallery/send-contact.png)                   |
| Enviar localização        | ![Send Location](./gallery/send-location.png)                 |
| Enviar áudio              | ![Send Audio](./gallery/send-audio.png)                       |
| Enviar enquete            | ![Send Poll](./gallery/send-poll.png)                         |
| Enviar presença           | ![Send Presence](./gallery/send-presence.png)                 |
| Enviar link               | ![Send Link](./gallery/send-link.png)                         |
| Meus grupos               | ![My Group](./gallery/group-list.png)                         |
| Informações do grupo via link | ![Group Info From Link](./gallery/group-info-from-link.png) |
| Criar grupo               | ![Create Group](./gallery/group-create.png)                   |
| Entrar em grupo por link  | ![Join Group with Link](./gallery/group-join-link.png)        |
| Gerenciar participante    | ![Manage Participant](./gallery/group-manage-participant.png) |
| Minhas newsletters        | ![My Newsletter](./gallery/newsletter-list.png)               |
| Meus contatos             | ![My Contacts](./gallery/contact-list.png)                    |
| Perfil comercial          | ![Business Profile](./gallery/business-profile.png)           |

### Observação para Mac OS

- Faça isso se encontrar este erro: `invalid flag in pkg-config --cflags: -Xpreprocessor`
  `export CGO_CFLAGS_ALLOW="-Xpreprocessor"`

## Importante

- Este projeto é não oficial e não possui afiliação com o WhatsApp.
- Use a API oficial do WhatsApp para evitar problemas.
- Só é possível executar MCP ou REST API por vez; essa é uma limitação da biblioteca whatsmeow. MCP independente estará disponível
  no futuro.
