# FitMais

Projeto de demonstração de uma arquitetura baseada em microsserviços utilizando Java, Spring Boot, RabbitMQ, MySQL e Docker.

## Arquitetura de infra e eventos

O sistema é composto por:

- fitmais-api
- fitmais-notification-service
- RabbitMQ
- MySQL

```mermaid
flowchart LR
    Client["Cliente / Front-end"]

    subgraph Docker["docker compose (fitmais-infra)"]
        API["fitmais-api\n:8080"]
        MySQL[("MySQL\n:3306")]
        Rabbit{{"RabbitMQ\nexchange: usuario.exchange"}}
        Queue["usuario.criado.queue"]
        DLQ["usuario.criado.dlq"]
        Notify["fitmais-notification-service\n:8081"]
    end

    SMTP["Servidor SMTP\n(Gmail)"]

    Client -->|"REST (JWT)"| API
    API -->|"JPA / Flyway"| MySQL
    API -->|"publica usuario.criado"| Rabbit
    Rabbit --> Queue
    Queue -->|"consome"| Notify
    Queue -.->|"falha após 3 tentativas"| DLQ
    Notify -->|"envia e-mail de boas-vindas"| SMTP
```

Fluxo de eventos até o momento:

1. A API recebe o cadastro de um usuário.
2. A API publica um evento no RabbitMQ.
3. O Notification Service consome o evento.
4. O e-mail é enviado.
5. Em caso de falha:
   - Retry automático.
   - Após esgotar as tentativas, a mensagem é enviada para a Dead Letter Queue (DLQ).

---

## Estrutura do projeto

```text
workspace/
├── fitmais-infra/
├── fitmais-api/
└── fitmais-notification-service/
```

---

## Clonando os projetos

```bash
git clone https://github.com/felipefzm/fitmais-infra.git
git clone https://github.com/felipefzm/fitmais-api.git
git clone https://github.com/felipefzm/fitmais-notification-service.git
```

---

## Pré-requisitos

- Docker
- Docker Compose
- Git

## Configuração

Na pasta `fitmais-infra`:

```bash
cp .env.example .env
```

Edite o arquivo `.env` para alterar as credenciais ou configurações.

---

## Executando

Na pasta `fitmais-infra` execute:

```bash
docker compose up --build
```

O Docker irá subir automaticamente:

- MySQL
- RabbitMQ
- FitMais API
- FitMais Notification Service

---

## Tecnologias

- Java 17
- Spring Boot
- Spring Data JPA
- Spring Security
- RabbitMQ
- MySQL
- Docker
- Docker Compose
- Flyway

---

## Funcionalidades da aplicação por inteiro

- Cadastro de usuários
- Autenticação com Access Token (JWT)
- Renovação de sessão com Refresh Token
- Criação de persona (perfil físico: idade, sexo, peso, altura, nível de atividade, objetivo e % de gordura corporal) (fitmais-api)
- Criação de alimentos, refeições e dietas (fitmais-api)
- Cálculo de macronutrientes (proteína, carboidrato, gordura e calorias) (fitmais-api)
- Publicação de eventos no RabbitMQ
- Consumo de mensagens pelo Notification Service
- Envio de e-mails assíncrono
- Retry automático em falhas de processamento
- Dead Letter Queue (DLQ) para mensagens que excederam o limite de tentativas
- Persistência em MySQL
- Comunicação assíncrona entre microsserviços

---

## Rodando os serviços de forma independente

O `docker compose` deste repositório sobe o sistema inteiro de uma vez, mas cada aplicação também pode rodar sozinha (com seu próprio `Dockerfile`, fora deste compose) — útil para rodar/depurar só uma parte do sistema. O passo a passo (build da imagem, variáveis de ambiente, como apontar para um MySQL/RabbitMQ externo) está no README de cada repositório:

- fitmais-api → seção "Rodando com Docker (apenas com o Dockerfile deste projeto)"
- fitmais-notification-service → seção "Rodando com Docker (apenas com o Dockerfile deste projeto)"

Importante: o `fitmais-notification-service` não expõe nenhuma API própria — sozinho, ele só fica escutando a fila `usuario.criado.queue` do RabbitMQ e não faz nada até que a `fitmais-api` (ou uma mensagem publicada manualmente) gere um evento.

---

## Repositórios relacionados

- fitmais-api
- fitmais-notification-service