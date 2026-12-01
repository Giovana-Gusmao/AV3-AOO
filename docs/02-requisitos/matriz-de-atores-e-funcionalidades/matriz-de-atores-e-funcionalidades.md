### Matriz de Atores e Funcionalidades (RF-001 a RF-036)

**Objetivo do Artefato:**
Esta matriz tem como objetivo mapear e cruzar os Requisitos Funcionais (RF) do sistema com os atores (perfis de usuário) que possuem permissão para acessá-los. Ela serve como uma ferramenta de validação do escopo, garantindo que as responsabilidades de cada perfil estejam alinhadas com as regras de negócio (RN) e os Casos de Uso (UC) definidos no projeto.

**Como Ler a Matriz:**
* **X:** Indica que a funcionalidade é diretamente acessível (via interface) ao perfil autorizado.
* **— (Traço):** Indica ausência de acesso direto ou visualização por aquele perfil.
* **Sist.:** Indica uma operação interna executada automaticamente pelo sistema no contexto daquela funcionalidade (ex: validações de background, criação de vínculos automáticos, auditoria e controle de acesso), não sendo uma ação manual do usuário.
* O acesso a qualquer funcionalidade está intrinsecamente condicionado às permissões atribuídas ao perfil e às regras de segurança (RN-019 a RN-021).

**Mapeamento de Funcionalidades por Ator:**

| Requisitos | Funcionalidades | Administrador | Recepcionista | Psicólogo |
| :--- | :--- | :---: | :---: | :---: |
| **RF-001** | Autenticar usuário | X | X | X |
| **RF-002** | Gerenciar usuários | X | — | — |
| **RF-003** | Ativar e bloquear usuários | X | — | — |
| **RF-004** | Gerenciar perfis e permissões | X | — | — |
| **RF-005** | Gerenciar unidades | X | — | — |
| **RF-006** | Gerenciar profissionais | X | — | — |
| **RF-007** | Vincular psicólogo à unidade | X | — | — |
| **RF-008** | Consultar profissionais por unidade | X | — | — |
| **RF-009** | Visualizar painel geral | X | — | — |
| **RF-010** | Cadastrar paciente | — | X | — |
| **RF-011** | Pesquisar paciente | — | X | — |
| **RF-012** | Atualizar dados administrativos do paciente | — | X | — |
| **RF-013** | Gerenciar disponibilidade | — | — | X |
| **RF-014** | Consultar agenda do psicólogo | — | — | X |
| **RF-015** | Consultar disponibilidade para agendamento | — | X | — |
| **RF-016** | Realizar agendamento | — | X | — |
| **RF-017** | Confirmar agendamento | — | X | — |
| **RF-018** | Cancelar agendamento | — | X | — |
| **RF-019** | Reagendar consulta | — | X | — |
| **RF-020** | Validar disponibilidade | — | Sist. | — |
| **RF-021** | Impedir conflito de agenda | — | Sist. | — |
| **RF-022** | Criar vínculo no primeiro agendamento | — | Sist. | — |
| **RF-023** | Consultar pacientes vinculados | — | — | X |
| **RF-024** | Registrar atendimento | — | — | X |
| **RF-025** | Consultar histórico de atendimentos | — | — | X |
| **RF-026** | Corrigir registro de atendimento | — | — | X |
| **RF-027** | Controlar acesso por permissões | Sist. | Sist. | Sist. |
| **RF-028** | Registrar auditoria | Sist. | Sist. | Sist. |
| **RF-029** | Consultar auditoria | X | — | — |
| **RF-030** | Registrar não comparecimento | — | X | — |
| **RF-031** | Atualizar situação após registro de atendimento | — | — | Sist. |
| **RF-032** | Gerenciar áreas de atuação | X | — | — |
| **RF-033** | Associar áreas de atuação ao psicólogo | X | — | — |
| **RF-034** | Gerenciar dados administrativos dos pacientes | X | — | — |
| **RF-035** | Gerenciar situação cadastral do paciente | X | — | — |
| **RF-036** | Sugerir horários alternativos (inovação) | — | X | — |

**Análise e Destaques da Matriz:**
* **Segurança e Rastreabilidade:** As funcionalidades de controle de acesso (RF-027) e auditoria (RF-028) são executadas pelo sistema (Sist.) para todos os perfis, garantindo que as operações sejam registradas de forma invisível ao usuário, conforme a **RN-021** e a **QA-01**.
* **Segregação de Funções:** Observa-se que o Administrador não possui acesso às rotinas operacionais de agendamento (RF-016 a RF-019), que são exclusivas da Recepcionista, e não possui acesso aos prontuários (RF-024), que são exclusivos do Psicólogo. Isso garante a privacidade do conteúdo clínico (**RN-007**).
* **Automação de Regras de Negócio:** Requisitos como validar disponibilidade (RF-020), impedir conflito (RF-021) e criar o vínculo automático (RF-022) foram delegados à coluna "Sist.", provando que são regras de negócio validadas pelo próprio software e não ações manuais da recepcionista.
* **Inovação:** O requisito RF-036 (Sugerir horários alternativos), que é o diferencial inovador do projeto, está mapeado como uma ação direta da Recepcionista, facilitando o seu dia a dia.
