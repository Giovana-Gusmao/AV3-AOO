# Explicação do diagrama de atividades

O diagrama de atividades representa o fluxo do processo de realização de um agendamento no sistema, demonstrando as ações executadas pela recepcionista e pelo sistema, as validações necessárias e os caminhos possíveis durante a operação.

## 1. Participantes e responsabilidades

O diagrama está dividido em duas raias (*swimlanes*), que representam os responsáveis pelas atividades:

- **Recepcionista:** responsável por selecionar ou cadastrar o paciente, selecionar o profissional e a unidade e informar a data e o horário desejados.
- **Sistema:** responsável por validar o vínculo profissional com a unidade, verificar a disponibilidade e os conflitos de horário, registrar o agendamento e criar o vínculo entre paciente e psicólogo quando necessário.

## 2. Descrição do fluxo de atividades

O processo começa com a recepcionista selecionando ou cadastrando o paciente. Em seguida, seleciona o profissional e a unidade desejados e informa a data e o horário para a consulta.

Após essas informações, o sistema realiza a validação do vínculo profissional com a unidade e da disponibilidade do psicólogo. Depois, verifica se existe conflito de horário com outro agendamento.

Na sequência, ocorre uma decisão: verificar se o vínculo profissional está ativo, se existe disponibilidade e se não há conflito de horário.

O diagrama apresenta dois caminhos:

### Caminho 1 — Validações atendidas

Quando existe vínculo profissional ativo, disponibilidade e ausência de conflito, o sistema:

1. Registra o agendamento válido.
2. Verifica se já existe vínculo entre o psicólogo e o paciente.
3. Caso o vínculo ainda não exista, cria o vínculo, se houver necessidade.
4. Conclui o registro do agendamento e do vínculo.

Caso o vínculo já exista, o sistema segue diretamente para a conclusão do registro, sem precisar criar outro vínculo.

### Caminho 2 — Validações não atendidas

Quando alguma das condições não é atendida, o sistema informa que o agendamento não pode ser realizado e solicita uma nova seleção de unidade, psicólogo, data ou horário.

O processo segue para o encerramento indicado no diagrama.

## 3. Região de atomicidade

A região tracejada do diagrama destaca as atividades relacionadas ao registro do agendamento e à criação do vínculo entre psicólogo e paciente.

A anotação presente no próprio diagrama indica que o registro do agendamento e a criação do vínculo, quando necessária, devem ocorrer juntos. Se uma das operações falhar, ambas devem ser desfeitas.

Essa representação destaca a necessidade de manter a consistência entre o registro da consulta e o vínculo entre paciente e psicólogo.

## 4. Considerações finais

O diagrama de atividades permite visualizar o processo de realização de um agendamento, desde a seleção do paciente até a conclusão do registro.

Sua relação com o UC-16 demonstra como as atividades descritas na especificação textual são organizadas em um fluxo, com responsabilidades distribuídas entre a recepcionista e o sistema, decisões e caminhos alternativos.

Dessa forma, o diagrama complementa a especificação textual do caso de uso, oferecendo uma representação visual do funcionamento do processo de agendamento.
