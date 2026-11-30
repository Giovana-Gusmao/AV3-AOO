# Explicação do diagrama de máquina de estados

O diagrama de máquina de estados representa o ciclo de vida de um agendamento no sistema, demonstrando os diferentes estados que uma consulta pode assumir e os eventos que provocam a transição entre eles.

A representação permite compreender em quais situações um agendamento pode ser confirmado, cancelado, reagendado, realizado ou encerrado por não comparecimento do paciente.

## 1. Estados do agendamento

O diagrama apresenta cinco estados:

- **Agendado:** representa uma consulta após a realização válida do agendamento.
- **Confirmado:** representa uma consulta cuja confirmação foi autorizada.
- **Cancelado:** representa uma consulta cujo cancelamento foi autorizado.
- **Realizado:** representa uma consulta cujo atendimento foi registrado validamente.
- **Não Compareceu:** representa uma consulta em que foi registrada a ausência do paciente após o horário previsto.

## 2. Descrição das transições

O diagrama apresenta as seguintes transições entre os estados:

- **Início → Agendado:** ocorre quando um agendamento válido é realizado.
- **Agendado → Agendado:** ocorre quando um reagendamento válido é realizado, mantendo o agendamento na situação Agendado.
- **Agendado → Confirmado:** ocorre quando a confirmação é autorizada.
- **Agendado → Cancelado:** ocorre quando o cancelamento é autorizado.
- **Confirmado → Agendado:** ocorre quando um reagendamento válido é realizado, preservando o histórico da alteração.
- **Confirmado → Cancelado:** ocorre quando o cancelamento é autorizado.
- **Agendado → Não Compareceu:** ocorre quando a ausência do paciente é registrada após o horário previsto.
- **Confirmado → Não Compareceu:** ocorre quando a ausência do paciente é registrada após o horário previsto.
- **Confirmado → Realizado:** ocorre quando o registro válido do atendimento é concluído.

Os estados Cancelado, Realizado e Não Compareceu possuem caminhos de encerramento no diagrama.

## 3. Relação com os casos de uso e regras de negócio

O diagrama está relacionado aos casos de uso responsáveis pelas operações que alteram a situação de um agendamento:

- **UC-16 — Realizar agendamento:** relacionado à entrada do agendamento no estado Agendado.
- **UC-17 — Confirmar agendamento:** relacionado à transição de Agendado para Confirmado.
- **UC-18 — Cancelar agendamento:** relacionado às transições para o estado Cancelado.
- **UC-19 — Reagendar consulta:** relacionado às transições de reagendamento que retornam o agendamento para Agendado.
- **UC-21 — Registrar atendimento:** relacionado à transição de Confirmado para Realizado.

O registro de não comparecimento também está representado no diagrama, conforme a responsabilidade da recepcionista estabelecida na RN-009.

A RN-014 define as situações válidas de um agendamento e estabelece quais operações podem ser realizadas em cada uma delas. Essa regra fundamenta as transições apresentadas no diagrama.

## 4. Considerações finais

O diagrama de máquina de estados permite visualizar como a situação de um agendamento pode mudar ao longo de seu ciclo de vida.

Sua representação facilita a compreensão dos estados possíveis, dos eventos que provocam as transições e das condições necessárias para que cada operação seja realizada. Dessa forma, contribui para a compreensão das regras de funcionamento dos agendamentos no sistema.
