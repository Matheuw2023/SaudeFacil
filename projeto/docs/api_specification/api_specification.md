# Especificação de APIs — SaúdeFácil

## Informações Gerais

- **Base URL:** `https://api.saudefacil.com/v1`
- **Formato:** JSON
- **Autenticação:** Bearer Token (JWT)
- **Encoding:** UTF-8

---

## Autenticação

Todas as rotas (exceto login e cadastro) exigem o header:

```
Authorization: Bearer <token_jwt>
```

O token é obtido no endpoint de login e expira em **24 horas**.

---

## 1. Módulo de Autenticação

### POST /auth/register
Cadastra um novo usuário (paciente).

**Request Body:**
```json
{
  "nome": "Maria da Silva",
  "cpf": "12345678901",
  "email": "maria@email.com",
  "senha": "senha123",
  "telefone": "85999990000"
}
```

**Response 201 Created:**
```json
{
  "id": "uuid-do-usuario",
  "nome": "Maria da Silva",
  "email": "maria@email.com",
  "perfil": "paciente",
  "criado_em": "2025-03-28T10:00:00Z"
}
```

**Response 400 Bad Request:**
```json
{
  "erro": "CPF já cadastrado no sistema"
}
```

---

### POST /auth/login
Autentica o usuário e retorna o token JWT.

**Request Body:**
```json
{
  "email": "maria@email.com",
  "senha": "senha123"
}
```

**Response 200 OK:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "uuid-do-usuario",
    "nome": "Maria da Silva",
    "perfil": "paciente"
  }
}
```

**Response 401 Unauthorized:**
```json
{
  "erro": "E-mail ou senha incorretos"
}
```

---

## 2. Módulo de Especialidades

### GET /especialidades
Retorna lista de especialidades disponíveis.

**Autenticação:** Não obrigatória

**Response 200 OK:**
```json
[
  {
    "id": "uuid-especialidade",
    "nome": "Clínica Geral",
    "descricao": "Atendimento geral para adultos"
  },
  {
    "id": "uuid-especialidade-2",
    "nome": "Pediatria",
    "descricao": "Atendimento para crianças até 12 anos"
  }
]
```

---

## 3. Módulo de Horários Disponíveis

### GET /horarios-disponiveis
Retorna os slots de horário disponíveis para agendamento.

**Autenticação:** Obrigatória

**Query Parameters:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| especialidade_id | UUID | Sim | ID da especialidade |
| data | DATE (YYYY-MM-DD) | Sim | Data desejada |

**Exemplo de requisição:**
```
GET /horarios-disponiveis?especialidade_id=uuid-esp&data=2025-04-10
```

**Response 200 OK:**
```json
[
  {
    "profissional_id": "uuid-prof",
    "profissional_nome": "Dr. João Souza",
    "horarios": ["08:00", "08:30", "09:00", "10:30"]
  }
]
```

---

## 4. Módulo de Agendamentos

### POST /agendamentos
Cria um novo agendamento.

**Autenticação:** Obrigatória (perfil: paciente)

**Request Body:**
```json
{
  "profissional_id": "uuid-do-profissional",
  "especialidade_id": "uuid-da-especialidade",
  "data_hora": "2025-04-10T08:00:00Z"
}
```

**Response 201 Created:**
```json
{
  "id": "uuid-agendamento",
  "paciente": "Maria da Silva",
  "profissional": "Dr. João Souza",
  "especialidade": "Clínica Geral",
  "data_hora": "2025-04-10T08:00:00Z",
  "status": "confirmado"
}
```

**Response 409 Conflict:**
```json
{
  "erro": "Horário não disponível"
}
```

---

### GET /agendamentos
Retorna agendamentos do usuário autenticado.

**Autenticação:** Obrigatória

**Query Parameters:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| status | STRING | Não | Filtrar por status |
| data_inicio | DATE | Não | Data inicial do filtro |
| data_fim | DATE | Não | Data final do filtro |

**Response 200 OK:**
```json
[
  {
    "id": "uuid-agendamento",
    "profissional": "Dr. João Souza",
    "especialidade": "Clínica Geral",
    "data_hora": "2025-04-10T08:00:00Z",
    "status": "confirmado"
  }
]
```

---

### PATCH /agendamentos/:id/cancelar
Cancela um agendamento existente.

**Autenticação:** Obrigatória (paciente dono do agendamento ou admin)

**Response 200 OK:**
```json
{
  "id": "uuid-agendamento",
  "status": "cancelado",
  "mensagem": "Agendamento cancelado com sucesso"
}
```

**Response 422 Unprocessable Entity:**
```json
{
  "erro": "Cancelamento não permitido com menos de 2 horas de antecedência"
}
```

---

### PATCH /agendamentos/:id/reagendar
Reagenda uma consulta para outro horário.

**Autenticação:** Obrigatória (paciente dono do agendamento)

**Request Body:**
```json
{
  "nova_data_hora": "2025-04-12T09:00:00Z"
}
```

**Response 200 OK:**
```json
{
  "id": "uuid-agendamento",
  "data_hora": "2025-04-12T09:00:00Z",
  "status": "confirmado",
  "mensagem": "Agendamento atualizado com sucesso"
}
```

---

## 5. Módulo Administrativo

### POST /admin/profissionais
Cadastra um novo profissional de saúde.

**Autenticação:** Obrigatória (perfil: admin)

**Request Body:**
```json
{
  "nome": "Dra. Ana Pereira",
  "registro_conselho": "CRM-CE 12345",
  "especialidade_id": "uuid-especialidade",
  "email": "ana@posto.com",
  "senha": "senha123"
}
```

**Response 201 Created:**
```json
{
  "id": "uuid-profissional",
  "nome": "Dra. Ana Pereira",
  "especialidade": "Ginecologia",
  "ativo": true
}
```

---

### GET /admin/relatorios/agendamentos
Retorna relatório de agendamentos por período.

**Autenticação:** Obrigatória (perfil: admin)

**Query Parameters:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| data_inicio | DATE | Sim | Início do período |
| data_fim | DATE | Sim | Fim do período |
| especialidade_id | UUID | Não | Filtrar por especialidade |
| profissional_id | UUID | Não | Filtrar por profissional |

**Response 200 OK:**
```json
{
  "periodo": {
    "inicio": "2025-04-01",
    "fim": "2025-04-30"
  },
  "totais": {
    "confirmados": 142,
    "cancelados": 18,
    "realizados": 130,
    "pendentes": 5
  },
  "por_especialidade": [
    {
      "especialidade": "Clínica Geral",
      "total": 95
    }
  ]
}
```

---

## 6. Códigos de Status HTTP Utilizados

| Código | Significado |
|---|---|
| 200 | OK — Requisição bem-sucedida |
| 201 | Created — Recurso criado com sucesso |
| 400 | Bad Request — Dados inválidos ou ausentes |
| 401 | Unauthorized — Token ausente ou inválido |
| 403 | Forbidden — Sem permissão para este recurso |
| 404 | Not Found — Recurso não encontrado |
| 409 | Conflict — Conflito (ex: horário já ocupado) |
| 422 | Unprocessable Entity — Regra de negócio violada |
| 500 | Internal Server Error — Erro interno do servidor |
