### Diagrama de Comunicação — Agendamento

**Objetivo do Artefato:**
Este diagrama tem como objetivo mostrar a interação e a troca de mensagens entre os objetos do sistema durante o fluxo de realização de um agendamento. Enquanto o Diagrama de Sequência foca na ordem temporal, o Diagrama de Comunicação foca na **organização estrutural** dos objetos e em como eles estão conectados para executar o caso de uso UC-16 (Realizar agendamento).

**Como Ler o Diagrama:**
* **Atores e Objetos:** A `Recepcionista` inicia o processo pela `Interface do sistema`. O fluxo passa pelo `controlador : Agendamentos`, que orquestra as chamadas para os objetos de domínio `agenda : Agenda`, `paciente : Paciente`, `agendamento : Agendamento` e `vinculo : Psicólogo-Paciente`.
* **Numeração das Mensagens:** Os números (1, 2, 3...) indicam a ordem em que as mensagens são trocadas. Mensagens com numeração hierárquica (ex: `5a.1`, `5a.2`) representam fluxos alternativos ou de exceção.
* **Fluxo Principal (Caminho Feliz):** A recepcionista solicita o agendamento (1), o sistema processa (2), valida a situação cadastral do paciente (3), valida o vínculo e a disponibilidade (4 e 5), registra o agendamento junto com o vínculo e a auditoria na mesma transação (6, 6.1 e 6.2) e, por fim, reserva o horário na agenda (7).

**Relação com o Sistema:**
* **Demonstração de Regras de Negócio:** O diagrama evidencia a comunicação para atender regras cruciais, como a **RN-004** e **RN-005** (criação automática do vínculo Psicólogo-Paciente no primeiro agendamento válido, representada pela mensagem `6.2: [inexistente] Criar vínculo`).
* **Transação e Segurança:** O diagrama mostra que o `controlador` só prossegue para a gravação do agendamento (`6: [todas as validações atendidas]`) se as validações anteriores passarem. Além disso, a comunicação com o objeto `auditoria` (mensagem 8) comprova o requisito de segurança **RNF-005** (rastreabilidade das operações).
* **Tratamento de Exceções (Sugestão de Horários):** O fluxo alternativo `5a.3` ilustra a comunicação com a `agenda` para buscar opções quando há conflito, atendendo ao **RF-036** (sugerir até cinco horários alternativos sem reservar).
* **Equivalência com a Sequência:** Este diagrama é semanticamente equivalente ao **SEQ-01** do Diagrama de Sequência, detalhando os mesmos requisitos e atores, o que reforça a consistência da modelagem comportamental do projeto.
