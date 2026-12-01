### Diagrama de Atividades — Agendamento

**Objetivo do Artefato:**
Este diagrama tem como objetivo detalhar o fluxo de trabalho (workflow) do processo de agendamento de consultas. Ele mostra o passo a passo das ações executadas, dividindo as responsabilidades entre a **Recepcionista** (usuário) e o **Sistema**, além de mapear as decisões, os caminhos alternativos e as regras de negócio aplicadas durante a execução do caso de uso UC-16.

**Como Ler o Diagrama:**
* **Raias:** O diagrama está dividido em duas raias verticais. A raia da esquerda mostra as ações manuais da `Recepcionista`. A raia da direita mostra as validações e processamentos automáticos feitos pelo `Sistema`.
* **Nós de Decisão (losangos):** Indicam os pontos onde o fluxo se divide com base em uma condição (Sim/Não). Exemplo: "Cadastro e vínculo válidos?", "Horário disponível e sem conflito?" e "Já existe vínculo?".
* **Fluxo Principal:** O caminho direto (setas para baixo) representa o cenário de sucesso: a recepcionista insere os dados, o sistema valida, verifica a disponibilidade, registra o agendamento, cria o vínculo (se necessário) e conclui a transação.
* **Fluxo Alternativo (parte inferior):** O grande bloco na parte de baixo do diagrama representa o fluxo de exceção acionado quando o horário desejado não está disponível, incluindo a busca e apresentação de sugestões.

**Relação com o Sistema:**
* **Integração de Regras de Negócio:** O diagrama evidencia o momento exato em que várias regras são aplicadas. Por exemplo, a validação de "paciente ativo" e "vínculo psicólogo-unidade" antes de prosseguir (RN-002 e RN-023); e a verificação de "conflito de horário" (RN-012).
* **Criação Automática de Vínculo (RF-022):** O nó de decisão "Já existe vínculo?" e a atividade "Criar vínculo" mostram a automação exigida pela regra de negócio, onde o primeiro agendamento válido entre um paciente e um psicólogo cria o vínculo entre eles.
* **Transação e Integridade:** A atividade "Reservar horário, atualizar agenda e registrar auditoria" seguida de "Concluir transação e informar sucesso" comprova o requisito de manter a consistência dos dados. O rodapé do diagrama reforça que, em caso de falha, a transação é revertida (rollback), garantindo a integridade.
* **Inovação sem Reserva (RF-036 / UC-30):** O fluxo inferior demonstra claramente a regra de "sugestões sem reserva automática". Se o sistema buscar até 5 horários compatíveis e a recepcionista selecionar um, o fluxo retorna para a validação (não pula a etapa de confirmação), provando que o sistema apenas sugere, mas não reserva sozinho.
* **Rastreabilidade:** Este diagrama é a representação visual do **ATV-01** mapeado na matriz, detalhando o comportamento do sistema e servindo de base direta para a implementação do Serviço de Agenda.
