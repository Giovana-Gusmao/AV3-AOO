# Explicação dos diagramas de sequência

Os diagramas de sequência foram elaborados a partir das especificações textuais dos casos de uso, com o objetivo de representar as interações entre os participantes do sistema durante a execução de determinadas funcionalidades.

Enquanto as especificações textuais descrevem os fluxos de cada caso de uso, os diagramas de sequência demonstram a troca de mensagens entre os participantes, a ordem das operações e as respostas produzidas pelo sistema.

Neste projeto, foram elaborados três diagramas de sequência, relacionados aos casos de uso UC-16, UC-18 e UC-21.

## 1. Diagrama de sequência — Agendamento

**Caso de uso relacionado:** UC-16 — Realizar agendamento.

**Participantes:** Recepção, Agendamento, Disponibilidade e Vínculo.

### Descrição

O diagrama representa as interações envolvidas na realização de um agendamento, conforme o fluxo definido no UC-16.

O processo começa quando a Recepção envia os dados da consulta ao componente Agendamento, por meio da mensagem `agendarConsulta(dados)`.

Em seguida, o componente Agendamento solicita a validação da disponibilidade por meio de `validarDisponibilidade()`. O componente Disponibilidade realiza a verificação e retorna o resultado.

Depois, o Agendamento verifica a existência de vínculo entre o paciente e o psicólogo, utilizando `existeVinculo()`. Na sequência, realiza a verificação de conflito de horário por meio de `verificarConflito()`.

O diagrama apresenta uma estrutura alternativa com duas possibilidades:

- **Disponível e sem conflito:** o agendamento recebe a situação `Agendado`, solicita a criação do vínculo por meio de `criarVinculo()` e retorna `true` à Recepção.
- **Indisponível ou com conflito:** o sistema retorna `false (motivo)` à Recepção, indicando que o agendamento não pôde ser concluído.

Dessa forma, o diagrama representa as verificações necessárias para a realização do agendamento, conforme o fluxo principal e as condições de validação descritas no UC-16.

## 2. Diagrama de sequência — Cancelamento

**Caso de uso relacionado:** UC-18 — Cancelar agendamento.

**Participantes:** Recepção e Agendamento.

### Descrição

O diagrama representa a interação entre a Recepção e o componente Agendamento durante o processo de cancelamento de uma consulta, conforme definido no UC-18.

O processo começa quando a Recepção solicita o cancelamento, enviando o identificador da consulta por meio da mensagem `cancelar(idAgendamento)`.

Em seguida, o componente Agendamento executa `verificarSituacao()` para consultar a situação atual do agendamento.

O diagrama apresenta uma estrutura alternativa com duas possibilidades:

- **Agendado ou Confirmado:** o sistema altera a situação da consulta para `Cancelado` e retorna `true` à Recepção.
- **Situação encerrada:** o sistema não realiza o cancelamento e retorna `false (motivo)` à Recepção.

Assim, o diagrama representa a verificação da situação do agendamento e a alteração para Cancelado quando a operação é permitida, conforme o UC-18.

## 3. Diagrama de sequência — Atendimento

**Caso de uso relacionado:** UC-21 — Registrar atendimento.

**Participantes:** Psicólogo, Atendimento e Agendamento.

### Descrição

O diagrama representa as interações necessárias para registrar um atendimento realizado pelo psicólogo, conforme definido no UC-21.

O processo começa quando o Psicólogo envia os dados do atendimento ao componente Atendimento, por meio da mensagem `registrarAtendimento(dados)`.

Em seguida, o componente Atendimento solicita ao componente Agendamento a consulta da situação, utilizando `consultarSituacao()`.

O componente Agendamento retorna as informações referentes à situação da consulta e ao responsável pelo atendimento.

O diagrama apresenta uma estrutura alternativa com duas possibilidades:

- **Realizado pelo psicólogo responsável:** o componente Atendimento executa `salvar()` e, em seguida, solicita ao Agendamento a atualização da situação para `Realizado`, por meio de `atualizarSituacao("Realizado")`. Após a atualização, o sistema retorna `true` ao Psicólogo.
- **Não realizado pelo responsável:** o sistema retorna `false (motivo)` ao Psicólogo, indicando que o registro não foi concluído.

Dessa forma, o diagrama representa a verificação da situação e do responsável pela consulta, o salvamento do atendimento e a atualização do agendamento para Realizado, conforme o UC-21.

## Considerações finais

Os diagramas de sequência complementam as especificações textuais dos casos de uso, apresentando visualmente a ordem das interações necessárias para executar determinadas funcionalidades do sistema.

O diagrama de Agendamento representa as verificações de disponibilidade, existência de vínculo e conflito de horário. O diagrama de Cancelamento demonstra a verificação da situação da consulta antes de sua alteração para Cancelado. Já o diagrama de Atendimento apresenta a consulta da situação e do responsável, o salvamento do registro e a atualização do agendamento para Realizado.

Dessa maneira, os diagramas permitem compreender como os participantes interagem durante a execução dos fluxos representados nos respectivos casos de uso.
