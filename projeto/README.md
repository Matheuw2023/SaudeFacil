# SaúdeFácil - Sistema de agendamento para postos de saude comunitários

## Sobre o projeto

O SaúdeFácil é um sistema web e mobile pra facilitar o agendamento de consultas em postos de saúde comunitários. A ideia surgiu observando o problema das filas enormes e da dificuldade que as pessoas tem pra marcar uma consulta simples no posto.

A plataforma permite que o paciente agende sua consulta pelo celular ou computador, sem precisar ir pessoalmente pegar uma ficha.

---

## O problema

Quem já foi em posto de saúde sabe como é: você chega cedo, pega uma ficha, espera horas, e às vezes ainda não consegue ser atendido. Não existe uma forma digital de marcar horário na maioria dos postos comunitários, tudo ainda é feito no papel ou pessoalmente.

Isso causa:
- Filas enormes principalmente de manhã cedo
- Consultas perdidas porque o paciente esqueceu o horário
- Dificuldade pra os profissionais de saúde se organizarem
- Desperdício de horários vagos que poderiam ser aproveitados

---

## Objetivos

- Paciente consegue agendar, cancelar e reagendar consultas pelo app ou site
- Profissionais de saude visualizam a agenda deles
- Administrador do posto gerencia horários e gera relatórios
- Sistema manda notificação por email lembrando da consulta

---

## Escopo

O que vai ter no sistema:
- Cadastro e login de usuários (paciente, médico, admin)
- Agendamento de consultas com seleção de data e horário
- Cancelamento e reagendamento
- Notificações por email
- Painel administrativo

O que não vai ter (fica pra depois):
- Prontuário eletrônico
- Integração com sistemas do governo tipo e-SUS
- Videoconsulta

---

## Arquitetura geral

O sistema funciona com frontend separado do backend, se comunicando por uma API REST. Tem a versão web feita em React e o app mobile em React Native, ambos consumindo o mesmo backend em Node.js com banco PostgreSQL.

```
[Site React]     [App React Native]
      \                /
       \              /
        [API Node.js + Express]
               |
          [PostgreSQL]
               |
     [Email - Nodemailer]
```

Mais detalhes em `docs/architecture/architecture.md`

---

## Tecnologias

| O que | Tecnologia escolhida |
|---|---|
| Site (web) | React.js |
| App mobile | React Native |
| Backend | Node.js com Express |
| Banco de dados | PostgreSQL |
| Login/autenticação | JWT |
| Emails | Nodemailer |
| Hospedagem | Vercel (front) e Render (back) |

---

## Relação com ODS 11

O ODS 11 fala sobre cidades e comunidades sustentáveis e inclusivas. Esse projeto se relaciona com isso porque:

- Facilita o acesso à saúde pra população de bairros periféricos que dependem de postos comunitários
- Reduz deslocamentos desnecessários (as pessoas não precisam ir até o posto só pra pegar uma ficha)
- Elimina papel do processo de agendamento
- Torna o serviço de saúde pública mais organizado e acessível

---

## Cronograma Etapa 2 (N708)

| Semana | O que será feito |
|---|---|
| 1 | Configuração do projeto, ambiente e repositório |
| 2 | Backend: autenticação e cadastro de usuários |
| 3 | Backend: módulo de agendamento |
| 4 | Frontend web: telas de login e agendamento |
| 5 | Frontend web: painel do admin |
| 6 | App mobile: telas principais |
| 7 | Integração e testes |
| 8 | Ajustes finais e deploy |

---

## Equipe

| Nome | Matrícula | Função |
|---|---|---|
| Matheus Pedrosa Aresi | 2327080 | Desenvolvimento geral e documentação |

---

## Prática extensionista

> Nota: a prática extensionista com organização parceira não foi realizada nessa entrega. O projeto fica sujeito à penalidade prevista no enunciado (máximo 2,5 pontos).

---

## Estrutura do repositório

```
projeto/
├── README.md
├── docs/
│   ├── requirements/
│   │   └── requirements.md
│   ├── architecture/
│   │   └── architecture.md
│   ├── database/
│   │   └── database_model.md
│   └── api/
│       └── api_specification.md
└── prototypes/
    └── (wireframes das telas)
```
