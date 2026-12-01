### Diagrama de Máquina de Estados — Agendamento

**Objetivo do Artefato:**
Este diagrama tem como objetivo representar o ciclo de vida de um agendamento no sistema. Ele descreve as cinco situações possíveis (estados) pelas quais uma consulta passa, desde a sua criação até o seu encerramento, além de mapear os eventos e condições que disparam as transições entre esses estados.

**Como Ler o Diagrama:**
* **Estado Inicial (círculo preto):** O fluxo começa quando um agendamento válido é criado para um paciente ativo.
* **Estados (retângulos arredondados):** Representam as cinco situações da regra de negócio **RN-014**: `Agendado`, `Confirmado`, `Realizado`, `Cancelado` e `Não Compareceu`.
* **Transições (setas):** Indicam a mudança de estado. O texto acima da seta mostra o evento, e o texto entre colchetes `[ ]` representa a condição (guarda) para que a transição ocorra. Por exemplo, a seta de "Agendado" para "Confirmado" exige uma "Confirmação autorizada".
* **Estado Final (círculo preto com borda):** Indica que o ciclo de vida daquele agendamento foi encerrado, não havendo mais transições possíveis a partir dele.

**Relação com o Sistema:**
* **Controle de Regras de Negócio (RN-014):** O diagrama comprova que o sistema restringe os estados exatamente às cinco situações definidas na modelagem, impedindo, por exemplo, que um agendamento vá de "Cancelado" direto para "Realizado".
* **Fluxo de Reagendamento:** A transição de `Confirmado` ou `Não Compareceu` de volta para `Agendado` ilustra a regra de reagendamento. O texto `[paciente ativo] / preservar histórico` comprova que o sistema valida o paciente e mantém a rastreabilidade do agendamento anterior (atendendo à RN-023).
* **Integração com o Atendimento (RN-015):** A transição do estado `Confirmado` para `Realizado` só ocorre com o evento "Registro válido do atendimento concluído pelo psicólogo responsável". Isso comprova a regra de que o atendimento e sua primeira versão devem ser gravados antes de a consulta mudar para o estado final de Realizado (RF-031).
* **Prevenção de Erros:** O sistema bloqueia ações em estados incompatíveis. Por exemplo, a ação de "Registrar ausência" só é permitida se o horário previsto já passou (`[após horário previsto]`), impedindo que a recepcionista marque uma falta antes do tempo.
* **Rastreabilidade:** Este diagrama está diretamente ligado ao **EST-01** da matriz e atende ao critério do barema que exige a representação de um ciclo de vida relevante para o domínio.
