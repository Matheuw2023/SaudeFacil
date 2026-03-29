# Arquitetura do Sistema — SaúdeFácil

## 1. Descrição da Arquitetura

O SaúdeFácil adota uma arquitetura **Cliente-Servidor baseada em API REST**, com separação clara entre frontend, backend e banco de dados. Essa abordagem permite que múltiplos clientes (web e mobile) consumam os mesmos serviços do backend, garantindo consistência e facilitando a manutenção.

O padrão arquitetural principal é o **MVC (Model-View-Controller)** no backend, complementado pelo padrão **Repository** para abstração do acesso ao banco de dados.

---

## 2. Diagrama de Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                     CLIENTES                            │
│                                                         │
│   ┌──────────────────┐    ┌──────────────────────────┐  │
│   │  Frontend Web    │    │   App Mobile             │  │
│   │  React.js        │    │   React Native           │  │
│   │  (Vercel)        │    │   (Android / iOS)        │  │
│   └────────┬─────────┘    └───────────┬──────────────┘  │
└────────────┼──────────────────────────┼─────────────────┘
             │           HTTPS          │
             └──────────────┬───────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                    BACKEND                               │
│                                                         │
│   ┌────────────────────────────────────────────────┐    │
│   │              API Gateway / Router              │    │
│   │              (Express.js)                      │    │
│   └──────┬──────────────┬──────────────┬───────────┘    │
│          │              │              │                 │
│   ┌──────▼──────┐ ┌─────▼──────┐ ┌────▼────────────┐   │
│   │  Auth       │ │  Agenda    │ │  Notificações   │   │
│   │  Module     │ │  Module    │ │  Module         │   │
│   │  (JWT)      │ │            │ │  (Email/SMS)    │   │
│   └──────┬──────┘ └─────┬──────┘ └─────────────────┘   │
│          │              │                               │
│   ┌──────▼──────────────▼──────────────────────────┐    │
│   │           Repository Layer                     │    │
│   └────────────────────────┬───────────────────────┘    │
└───────────────────────────-┼────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────┐
│                  BANCO DE DADOS                          │
│                  PostgreSQL (Render)                     │
└─────────────────────────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────┐
│               SERVIÇOS EXTERNOS                          │
│   Nodemailer (e-mail)    |    Twilio (SMS)               │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Componentes do Sistema

### 3.1 Frontend Web (React.js)
Responsável pela interface do usuário acessada via navegador. Consome a API REST do backend via requisições HTTP. Utiliza **React Router** para navegação e **Axios** para chamadas HTTP.

**Principais telas:**
- Tela de login e cadastro
- Tela de agendamento (seleção de especialidade, data e horário)
- Painel do paciente (histórico e agendamentos ativos)
- Painel do profissional de saúde (agenda)
- Painel administrativo (gestão e relatórios)

### 3.2 App Mobile (React Native)
Versão mobile do sistema, compatível com Android e iOS. Compartilha a lógica de negócio e consome a mesma API do frontend web. Utiliza **React Navigation** para navegação entre telas.

### 3.3 Backend (Node.js + Express)
Camada responsável por toda a lógica de negócio, autenticação e comunicação com o banco de dados. Organizado em módulos:

- **Auth Module:** registro, login, geração e validação de JWT;
- **Agenda Module:** CRUD de agendamentos, consulta de horários disponíveis, regras de negócio;
- **Notificações Module:** envio de e-mails e SMS usando serviços externos.

### 3.4 Banco de Dados (PostgreSQL)
Armazena todos os dados do sistema. Escolhido por ser relacional, gratuito e robusto para o volume esperado de dados. Gerenciado via ORM **Prisma**.

### 3.5 Serviços Externos
- **Nodemailer:** envio de e-mails transacionais (confirmação, lembrete, cancelamento);
- **Twilio:** envio de SMS de lembrete (opcional, dependendo de orçamento).

---

## 4. Padrões Arquiteturais Utilizados

| Padrão | Aplicação |
|---|---|
| MVC (Model-View-Controller) | Organização do backend em camadas (routes, controllers, models) |
| Repository Pattern | Abstração do acesso ao banco via Prisma |
| REST (Representational State Transfer) | Comunicação entre cliente e servidor via HTTP |
| JWT (JSON Web Tokens) | Autenticação stateless entre cliente e API |
| Observer (simplificado) | Disparo de notificações após eventos de agendamento |

---

## 5. Decisões Técnicas e Justificativas

| Decisão | Justificativa |
|---|---|
| **React.js para o frontend web** | Ecossistema maduro, grande comunidade, facilidade de componentização e reutilização de código |
| **React Native para mobile** | Permite compartilhamento de lógica com o frontend web, reduzindo tempo de desenvolvimento |
| **Node.js + Express para o backend** | JavaScript em toda a stack facilita o desenvolvimento solo ou em equipes pequenas; Express é leve e flexível |
| **PostgreSQL como banco de dados** | Banco relacional robusto, gratuito, ideal para dados estruturados como agendamentos |
| **Prisma como ORM** | Geração automática de tipagem, migrações simplificadas e boa documentação |
| **JWT para autenticação** | Stateless, escalável, sem necessidade de sessões no servidor |
| **Vercel + Render para hospedagem** | Planos gratuitos suficientes para MVPs e projetos acadêmicos |

---

## 6. Fluxo Principal de Agendamento

```
Paciente         Frontend           Backend           Banco de Dados
   │                │                  │                    │
   │── Acessa ──────>│                  │                    │
   │                │── GET /slots ────>│                    │
   │                │                  │── SELECT slots ────>│
   │                │                  │<── slots disponíveis│
   │                │<── lista slots ───│                    │
   │── Seleciona ───>│                  │                    │
   │── Confirma ────>│                  │                    │
   │                │── POST /agenda ──>│                    │
   │                │                  │── INSERT agenda ───>│
   │                │                  │<── confirmado ──────│
   │                │                  │── Envia e-mail ────>│(Nodemailer)
   │                │<── 201 Created ───│                    │
   │<── Confirmação ─│                  │                    │
```
