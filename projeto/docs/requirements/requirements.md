# Documento de Requisitos — SaúdeFácil

## 1. Perfis de Usuários

### 1.1 Paciente
Cidadão que utiliza o sistema para agendar consultas em postos de saúde comunitários. Pode ter acesso limitado à tecnologia, portanto a interface deve ser simples e intuitiva.

### 1.2 Profissional de Saúde (Médico/Enfermeiro)
Profissional cadastrado no posto de saúde que visualiza sua agenda, confirma ou cancela consultas e registra observações de atendimento.

### 1.3 Administrador do Posto
Responsável pela gestão do posto. Cadastra profissionais, define horários disponíveis, visualiza relatórios e gerencia o sistema como um todo.

---

## 2. Requisitos Funcionais (RF)

| ID | Descrição | Prioridade |
|---|---|---|
| RF01 | O sistema deve permitir o cadastro de pacientes com nome, CPF, data de nascimento, telefone e e-mail | Alta |
| RF02 | O sistema deve permitir login por e-mail e senha para todos os perfis | Alta |
| RF03 | O paciente deve conseguir visualizar os horários disponíveis por especialidade | Alta |
| RF04 | O paciente deve conseguir agendar uma consulta selecionando data, horário e especialidade | Alta |
| RF05 | O paciente deve conseguir cancelar um agendamento com até 2 horas de antecedência | Alta |
| RF06 | O paciente deve conseguir reagendar uma consulta existente | Média |
| RF07 | O sistema deve enviar notificação por e-mail ao paciente após o agendamento | Alta |
| RF08 | O sistema deve enviar lembrete por e-mail 24 horas antes da consulta | Média |
| RF09 | O profissional de saúde deve visualizar sua agenda diária e semanal | Alta |
| RF10 | O profissional de saúde deve poder confirmar ou cancelar consultas | Alta |
| RF11 | O administrador deve conseguir cadastrar, editar e desativar profissionais de saúde | Alta |
| RF12 | O administrador deve conseguir definir os horários de atendimento por profissional e especialidade | Alta |
| RF13 | O administrador deve conseguir visualizar relatórios de agendamentos por período | Média |
| RF14 | O sistema deve exibir histórico de consultas para o paciente | Média |
| RF15 | O sistema deve bloquear automaticamente horários já ocupados | Alta |

---

## 3. Requisitos Não-Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| RNF01 | O sistema deve estar disponível 99% do tempo (exceto manutenções programadas) | Disponibilidade |
| RNF02 | O tempo de resposta das principais ações não deve ultrapassar 3 segundos | Desempenho |
| RNF03 | O sistema deve suportar até 500 usuários simultâneos | Escalabilidade |
| RNF04 | As senhas devem ser armazenadas com criptografia (bcrypt) | Segurança |
| RNF05 | A comunicação entre cliente e servidor deve ser feita via HTTPS | Segurança |
| RNF06 | O token JWT deve expirar em 24 horas | Segurança |
| RNF07 | A interface deve ser responsiva e funcionar em telas a partir de 320px de largura | Usabilidade |
| RNF08 | O sistema deve seguir as diretrizes WCAG 2.1 nível AA de acessibilidade | Acessibilidade |
| RNF09 | O banco de dados deve ter backup automático diário | Confiabilidade |
| RNF10 | O código deve seguir padrões de documentação para facilitar manutenção futura | Manutenibilidade |

---

## 4. Regras de Negócio (RN)

| ID | Descrição |
|---|---|
| RN01 | Um paciente só pode ter um agendamento ativo por vez para o mesmo profissional |
| RN02 | Cancelamentos realizados com menos de 2 horas de antecedência não são permitidos pelo sistema |
| RN03 | Cada slot de horário comporta apenas 1 paciente |
| RN04 | Horários de atendimento são definidos pelo administrador e seguem dias da semana fixos |
| RN05 | O profissional de saúde não pode cancelar sua própria disponibilidade se houver agendamentos confirmados naquele horário |
| RN06 | O paciente deve ser notificado em caso de cancelamento iniciado pelo profissional ou administrador |

---

## 5. Histórias de Usuário

### Como paciente...

**HU01 — Agendamento de consulta**
> Como paciente, quero agendar uma consulta no posto de saúde pelo celular, para não precisar ir presencialmente pegar uma ficha.

**Critérios de aceitação:**
- Posso selecionar a especialidade desejada;
- Visualizo os horários disponíveis em formato de calendário;
- Recebo um e-mail de confirmação após o agendamento.

---

**HU02 — Cancelamento de consulta**
> Como paciente, quero cancelar minha consulta pelo app, para avisar o posto com antecedência caso não possa comparecer.

**Critérios de aceitação:**
- Posso cancelar até 2 horas antes da consulta;
- Recebo confirmação do cancelamento por e-mail.

---

**HU03 — Lembrete de consulta**
> Como paciente, quero receber um lembrete no dia anterior à consulta, para não esquecer o meu horário.

**Critérios de aceitação:**
- Recebo e-mail automático 24 horas antes da consulta com data, horário e nome do profissional.

---

### Como profissional de saúde...

**HU04 — Visualização da agenda**
> Como médico, quero visualizar minha agenda do dia e da semana, para me organizar com os atendimentos.

**Critérios de aceitação:**
- Visualizo lista de pacientes agendados por dia;
- Consigo filtrar por semana;
- Vejo o status de cada agendamento (confirmado, cancelado, pendente).

---

### Como administrador...

**HU05 — Gestão de profissionais**
> Como administrador, quero cadastrar e gerenciar os profissionais de saúde, para manter os dados do posto atualizados.

**Critérios de aceitação:**
- Posso cadastrar novos profissionais informando nome, CRM/COREN, especialidade e horários de atendimento;
- Posso desativar profissionais que não atuam mais no posto.

---

**HU06 — Relatório de agendamentos**
> Como administrador, quero visualizar relatórios de agendamentos por período, para analisar a demanda do posto.

**Critérios de aceitação:**
- Posso filtrar por data, especialidade e profissional;
- O relatório exibe total de agendamentos, cancelamentos e atendimentos realizados.
