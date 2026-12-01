### Diagramas de Sequência — Agendamento, Cancelamento e Atendimento

**Objetivo do Artefato:**
Estes três diagramas de sequência têm como objetivo detalhar a dimensão temporal das interações entre os atores e os objetos do sistema. Eles mostram a ordem exata em que as mensagens são trocadas para executar os fluxos mais críticos do domínio: a realização de um agendamento (UC-16), o cancelamento (UC-18) e o registro de atendimento (UC-21). 

**Como Ler os Diagramas:**
* **Linhas de Vida (Lifelines):** As caixas no topo representam os atores (Recepcionista, Psicólogo) e os objetos/serviços do sistema (Controlador, Agenda, Serviço de Atendimento, etc.).
* **Mensagens (setas):** As setas cheias representam chamadas de métodos (síncronas), e as setas tracejadas representam retornos de dados.
* **Fragmentos Combinados (`alt` e `opt`):** Os retângulos grandes com a etiqueta `alt` (alternativa) representam estruturas de decisão (if/else). O `opt` (opcional) representa um passo que só ocorre se uma condição for verdadeira.
* **Condições (colchetes):** O texto entre `[ ]` indica a regra de negócio ou validação que precisa ser verdadeira para aquele bloco ser executado.

---

#### 1. Sequência de Agendamento (SEQ-01)
* **Relação com o Sistema:** Demonstra o fluxo principal de criação de consulta. O bloco `alt` principal (`[validações atendidas]`) garante que o agendamento só é registrado se o paciente estiver ativo, o vínculo for válido e o horário estiver disponível. O bloco `opt [vínculo inexistente]` comprova a **RN-004**, criando o vínculo automaticamente. O fluxo alternativo na parte inferior detalha a **RN-025** (buscar até 5 horários alternativos sem reservar), mostrando que, se o horário não estiver disponível, o sistema retorna a lista de opções e aguarda uma nova interação da recepcionista.

#### 2. Sequência de Cancelamento (SEQ-02)
* **Relação com o Sistema:** Foca na segurança e integridade dos dados. O bloco `alt` exige que a operação seja autorizada e que a situação atual seja "Agendado" ou "Confirmado" para prosseguir. O diagrama demonstra que o cancelamento preserva o histórico e não exclui automaticamente o vínculo psicólogo-paciente (mantendo a integridade referencial). Além disso, a mensagem `9: atualizarDisponibilidade()` comprova a regra de liberar o horário na agenda quando uma consulta é cancelada.

#### 3. Sequência de Atendimento (SEQ-03)
* **Relação com o Sistema:** Ilustra o momento em que o psicólogo registra a consulta. O bloco `alt` só permite o registro se a consulta estiver "Confirmado" e o psicólogo for o responsável (validando a **RN-016**). A sequência exata `6: salvarAtendimento()`, `7: criarPrimeiraVersao()` e `8: atualizarSituacao("Realizado")` comprova a **RN-015** e o **RF-031**: a primeira versão do prontuário é gravada antes de a consulta mudar para "Realizado". Se houver falha, o bloco inferior (`[consulta não realizada...]`) previne o registro.

**Rastreabilidade:** 
Estes diagramas correspondem aos artefatos **SEQ-01, SEQ-02 e SEQ-03** mapeados na matriz de rastreabilidade (`AV3_MTZ_01`) e estão diretamente ligados aos requisitos RF-016, RF-018, RF-021, RF-022, RF-024 e RF-031.
