# Modelo de Dados — SaúdeFácil

## 1. Diagrama ER (Entidade-Relacionamento)

```
┌──────────────────┐         ┌──────────────────────┐
│     USUARIO      │         │    PROFISSIONAL       │
├──────────────────┤         ├──────────────────────-┤
│ PK id            │         │ PK id                 │
│    nome          │         │    nome               │
│    cpf (único)   │         │    registro_conselho  │
│    email (único) │         │    especialidade_id FK│
│    senha_hash    │         │    usuario_id FK ─────┼──┐
│    telefone      │         │    ativo              │  │
│    perfil        │         └──────────┬────────────┘  │
│    criado_em     │                    │               │
└────────┬─────────┘                    │               │
         │                             │               │
         │ 1                           │ 1             │ 1
         │                             │               │
         │ N                           │ N             │ N
         │                    ┌────────▼─────────────┐ │
         │                    │  DISPONIBILIDADE     │ │
         │                    ├──────────────────────┤ │
         │                    │ PK id                │ │
         │                    │    profissional_id FK│ │
         │                    │    dia_semana        │ │
         │                    │    hora_inicio       │ │
         │                    │    hora_fim          │ │
         │                    │    intervalo_min     │ │
         │                    └──────────────────────┘ │
         │                                             │
         │          ┌──────────────────────────────┐   │
         └──────────┤       AGENDAMENTO            ├───┘
                    ├──────────────────────────────┤
                    │ PK id                        │
                    │    paciente_id FK            │
                    │    profissional_id FK        │
                    │    especialidade_id FK       │
                    │    data_hora                 │
                    │    status                   │
                    │    observacao                │
                    │    criado_em                 │
                    │    atualizado_em             │
                    └──────────────────────────────┘
                                   │
                    ┌──────────────▼───────────────┐
                    │      NOTIFICACAO             │
                    ├──────────────────────────────┤
                    │ PK id                        │
                    │    agendamento_id FK         │
                    │    tipo                      │
                    │    canal                     │
                    │    enviado_em                │
                    │    status                    │
                    └──────────────────────────────┘

┌──────────────────┐
│  ESPECIALIDADE   │
├──────────────────┤
│ PK id            │
│    nome          │
│    descricao     │
│    ativo         │
└──────────────────┘
```

---

## 2. Descrição das Entidades e Relacionamentos

### 2.1 USUARIO
Representa todos os usuários do sistema, independente do perfil.

**Relacionamentos:**
- Um USUARIO pode ter um PROFISSIONAL associado (1:1);
- Um USUARIO (paciente) pode ter vários AGENDAMENTOS (1:N).

---

### 2.2 PROFISSIONAL
Representa médicos, enfermeiros e outros profissionais de saúde cadastrados no posto.

**Relacionamentos:**
- Um PROFISSIONAL pertence a uma ESPECIALIDADE (N:1);
- Um PROFISSIONAL tem várias DISPONIBILIDADES (1:N);
- Um PROFISSIONAL aparece em vários AGENDAMENTOS (1:N).

---

### 2.3 ESPECIALIDADE
Tabela de domínio com as especialidades médicas oferecidas pelo posto.

**Exemplos:** Clínica Geral, Pediatria, Ginecologia, Enfermagem.

---

### 2.4 DISPONIBILIDADE
Define os dias e horários em que um profissional atende.

**Relacionamentos:**
- Pertence a um PROFISSIONAL (N:1).

---

### 2.5 AGENDAMENTO
Registro central do sistema. Representa uma consulta marcada entre paciente e profissional.

**Relacionamentos:**
- Pertence a um USUARIO (paciente) (N:1);
- Pertence a um PROFISSIONAL (N:1);
- Pertence a uma ESPECIALIDADE (N:1);
- Pode ter várias NOTIFICACOES associadas (1:N).

---

### 2.6 NOTIFICACAO
Registro dos avisos enviados ao paciente (confirmação, lembrete, cancelamento).

**Relacionamentos:**
- Pertence a um AGENDAMENTO (N:1).

---

## 3. Dicionário de Dados

### Tabela: usuario

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Identificador único |
| nome | VARCHAR(150) | NOT NULL | Nome completo do usuário |
| cpf | VARCHAR(11) | UNIQUE, NOT NULL | CPF sem formatação |
| email | VARCHAR(200) | UNIQUE, NOT NULL | E-mail de acesso |
| senha_hash | VARCHAR(255) | NOT NULL | Senha criptografada com bcrypt |
| telefone | VARCHAR(20) | NULL | Telefone para contato |
| perfil | ENUM | NOT NULL | 'paciente', 'profissional', 'admin' |
| criado_em | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data de criação do registro |

---

### Tabela: especialidade

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Identificador único |
| nome | VARCHAR(100) | NOT NULL | Nome da especialidade |
| descricao | TEXT | NULL | Descrição breve |
| ativo | BOOLEAN | NOT NULL, DEFAULT TRUE | Indica se está ativa |

---

### Tabela: profissional

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Identificador único |
| nome | VARCHAR(150) | NOT NULL | Nome completo |
| registro_conselho | VARCHAR(30) | NOT NULL | CRM ou COREN |
| especialidade_id | UUID | FK → especialidade.id | Especialidade principal |
| usuario_id | UUID | FK → usuario.id | Usuário de acesso ao sistema |
| ativo | BOOLEAN | NOT NULL, DEFAULT TRUE | Indica se está ativo |

---

### Tabela: disponibilidade

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Identificador único |
| profissional_id | UUID | FK → profissional.id | Profissional relacionado |
| dia_semana | SMALLINT | NOT NULL | 0=Dom, 1=Seg, ..., 6=Sáb |
| hora_inicio | TIME | NOT NULL | Início do atendimento |
| hora_fim | TIME | NOT NULL | Fim do atendimento |
| intervalo_min | SMALLINT | NOT NULL, DEFAULT 30 | Duração de cada slot (minutos) |

---

### Tabela: agendamento

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Identificador único |
| paciente_id | UUID | FK → usuario.id | Paciente que agendou |
| profissional_id | UUID | FK → profissional.id | Profissional da consulta |
| especialidade_id | UUID | FK → especialidade.id | Especialidade da consulta |
| data_hora | TIMESTAMP | NOT NULL | Data e hora da consulta |
| status | ENUM | NOT NULL | 'pendente', 'confirmado', 'cancelado', 'realizado' |
| observacao | TEXT | NULL | Observações do profissional |
| criado_em | TIMESTAMP | NOT NULL, DEFAULT NOW() | Data de criação |
| atualizado_em | TIMESTAMP | NOT NULL | Data da última atualização |

---

### Tabela: notificacao

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Identificador único |
| agendamento_id | UUID | FK → agendamento.id | Agendamento relacionado |
| tipo | ENUM | NOT NULL | 'confirmacao', 'lembrete', 'cancelamento' |
| canal | ENUM | NOT NULL | 'email', 'sms' |
| enviado_em | TIMESTAMP | NULL | Data/hora do envio |
| status | ENUM | NOT NULL | 'pendente', 'enviado', 'falhou' |
