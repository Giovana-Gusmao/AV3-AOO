# Especificações Textuais dos Casos de Uso (UC-01 a UC-16)

Este documento descreve detalhadamente o comportamento de cada Caso de Uso, detalhando atores, pré-condições, fluxos principal e alternativos, exceções e pós-condições, garantindo o alinhamento com os Requisitos Funcionais (RF) e Regras de Negócio (RN).

---

## 🔐 Módulo de Acesso e Estrutura (Administrador)

### UC-01 — Autenticar usuário
* **Requisitos relacionados:** RF-001.
* **Ator principal:** Administrador, psicólogo ou recepcionista/atendente.
* **Objetivo:** Permitir que usuários cadastrados e ativos acessem a plataforma utilizando suas credenciais individuais.
* **Pré-condições:** O usuário está cadastrado e ativo; possui credenciais individuais.
* **Fluxo principal:**
  1. O usuário informa suas credenciais individuais.
  2. O sistema realiza a autenticação.
  3. O sistema permite o acesso às funcionalidades autorizadas para o usuário.
* **Fluxos alternativos:** Se desejar tentar novamente após uma rejeição, o usuário informa novas credenciais.
* **Exceções:**
  * Credenciais inválidas: o sistema deve negar a autenticação (CA-016.2).
  * O sistema deve impedir a autenticação de usuários bloqueados ou inativos (CA-016.3).
  * O sistema deve permitir acesso somente às funcionalidades autorizadas para o perfil do usuário (CA-016.4).
* **Pós-condições:** O usuário autenticado pode acessar as funcionalidades autorizadas conforme seu perfil e permissões.

### UC-02 — Gerenciar usuários
* **Requisitos relacionados:** RF-002.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir o cadastro e a atualização dos usuários da plataforma.
* **Pré-condições:** O administrador está autenticado e possui permissão para gerenciar usuários (RF-027 e RN-020).
* **Fluxo principal:**
  1. O administrador solicita o gerenciamento de usuários.
  2. O administrador escolhe cadastrar ou atualizar um usuário.
  3. No cadastro, informa os dados obrigatórios definidos pelo sistema.
  4. Na atualização, altera as informações do usuário.
  5. O sistema registra a operação realizada.
* **Fluxos alternativos:** O administrador pode optar pelo cadastro ou pela atualização de usuário.
* **Exceções:**
  * O sistema não permite criar usuários com identificador de acesso já utilizado por outra conta (CA-001.2).
  * Dados obrigatórios ausentes ou inválidos: o sistema informa o motivo da recusa e permite corrigir os dados (RNF-008).
* **Pós-condições:** O usuário é cadastrado ou atualizado, conforme a operação realizada.

### UC-03 — Ativar e bloquear usuários
* **Requisitos relacionados:** RF-003.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir ao administrador ativar ou bloquear o acesso de usuários.
* **Pré-condições:** O administrador está autenticado e possui permissão para realizar a operação.
* **Fluxo principal:**
  1. O administrador solicita a ativação ou o bloqueio de um usuário.
  2. O sistema verifica a autorização e realiza a operação solicitada.
  3. No bloqueio, o sistema impede novas autenticações, revoga as sessões ativas e nega novas operações protegidas por essas sessões.
  4. O sistema registra a alteração na auditoria.
* **Fluxos alternativos:** O administrador pode optar por ativar ou bloquear o acesso.
* **Exceções:** Permissão insuficiente: o sistema nega a operação. / Usuário inexistente: o sistema informa o motivo da recusa.
* **Pós-condições:** O acesso do usuário fica ativado ou bloqueado; no bloqueio, as sessões ativas são revogadas (CA-001.4).

### UC-04 — Gerenciar perfis e permissões
* **Requisitos relacionados:** RF-004.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir que o administrador defina e gerencie os perfis e as permissões associados aos usuários.
* **Pré-condições:** O administrador está autenticado e possui permissão para gerenciar perfis e permissões.
* **Fluxo principal:**
  1. O administrador solicita o gerenciamento de perfis e permissões.
  2. Seleciona o usuário cujas permissões serão gerenciadas.
  3. Define ou altera o perfil e as permissões do usuário.
  4. O sistema registra as alterações.
* **Fluxos alternativos:** O administrador pode desistir antes de salvar; os perfis e permissões permanecem inalterados.
* **Exceções:** Usuários sem a permissão correspondente não devem conseguir acessar funcionalidades restritas, inclusive por tentativa de acesso direto (CA-001.5).
* **Pós-condições:** O usuário possui o perfil e as permissões definidos pelo administrador.

### UC-05 — Gerenciar unidades
* **Requisitos relacionados:** RF-005.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir o cadastro e a atualização das unidades pertencentes à organização.
* **Pré-condições:** O administrador está autenticado e possui permissão para gerenciar unidades.
* **Fluxo principal:**
  1. O administrador solicita o gerenciamento de unidades.
  2. O administrador escolhe cadastrar uma nova unidade ou atualizar uma unidade existente.
  3. Se optar pelo cadastro, informa os dados necessários da nova unidade.
  4. Se optar por atualizar, o administrador seleciona uma unidade já cadastrada.
  5. Se a operação for de atualização, o sistema apresenta as informações da unidade selecionada.
  6. O administrador informa os dados e realiza as alterações necessárias, conforme a operação escolhida.
  7. O sistema registra a operação realizada.
* **Fluxos alternativos:** Se desistir do cadastro ou da atualização antes de salvar, a unidade permanece inalterada.
* **Exceções:** Dados obrigatórios ausentes ou inválidos: o sistema informa o motivo e não salva a unidade. / Permissão insuficiente: o sistema nega a operação (RF-027).
* **Pós-condições:** A unidade é cadastrada ou atualizada.

### UC-06 — Gerenciar profissionais
* **Requisitos relacionados:** RF-006.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir que o administrador visualize e mantenha as informações administrativas dos profissionais cadastrados.
* **Pré-condições:** O administrador está autenticado e possui permissão para acessar as informações administrativas dos profissionais.
* **Fluxo principal:**
  1. O administrador solicita o gerenciamento dos profissionais.
  2. O administrador escolhe cadastrar, consultar ou atualizar um profissional.
  3. Se optar pelo cadastro, informa os dados de identificação profissional e o registro no Conselho Regional de Psicologia (CRP).
  4. Se optar pela consulta, o sistema apresenta as informações do profissional selecionado.
  5. Se optar pela atualização, o administrador seleciona o profissional e altera as informações necessárias.
  6. O sistema registra a operação realizada.
* **Fluxos alternativos:** Na consulta, o administrador visualiza os dados sem realizar alteração; pode retornar à lista.
* **Exceções:** Dados profissionais obrigatórios ausentes ou inválidos: o sistema informa o motivo e não salva o cadastro. / O sistema impede a ativação de perfil profissional sem área de atuação (RN-022).
* **Pós-condições:** As informações administrativas dos profissionais permanecem disponíveis e atualizadas conforme as alterações realizadas.

### UC-07 — Vincular psicólogo à unidade
* **Requisitos relacionados:** RF-007.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir ao administrador criar e encerrar vínculos profissionais entre psicólogos e unidades.
* **Pré-condições:** O administrador está autorizado a gerenciar vínculos profissionais.
* **Fluxo principal:**
  1. O administrador solicita a criação ou o encerramento de um vínculo entre psicólogo e unidade.
  2. Seleciona o psicólogo e a unidade relacionados à operação.
  3. O sistema verifica as condições necessárias para realizar a operação.
  4. O sistema cria ou encerra o vínculo solicitado.
  5. O sistema preserva o histórico do vínculo.
* **Fluxos alternativos:** Se optar pelo encerramento, o sistema registra o fim do vínculo e preserva seu histórico.
* **Exceções:** O sistema não deve permitir vínculo ativo duplicado entre o mesmo psicólogo e a mesma unidade (CA-002.5).
* **Pós-condições:** O vínculo é criado ou encerrado. O histórico do vínculo permanece registrado, conforme RN-003.

### UC-08 — Consultar profissionais por unidade
* **Requisitos relacionados:** RF-008.
* **Ator principal:** Administrador.
* **Objetivo:** Permitir ao administrador consultar os profissionais vinculados a determinada unidade.
* **Pré-condições:** O administrador possui autorização para consultar as informações.
* **Fluxo principal:**
  1. O administrador solicita a consulta de profissionais por unidade.
  2. Seleciona a unidade desejada.
  3. O sistema apresenta os profissionais vinculados à unidade.
* **Fluxos alternativos:** Se não houver profissionais vinculados, o sistema apresenta a lista vazia.
* **Exceções:** Unidade inexistente ou não autorizada: o sistema informa o motivo e não apresenta dados indevidos.
* **Pós-condições:** Os profissionais vinculados à unidade selecionada são apresentados ao administrador.

### UC-09 — Visualizar painel geral
* **Requisitos relacionados:** RF-009.
* **Ator principal:** Administrador.
* **Objetivo:** Disponibilizar uma visão consolidada da organização.
* **Pré-condições:** O administrador está autorizado a consultar o painel geral.
* **Fluxo principal:**
  1. O administrador solicita a visualização do painel geral.
  2. O sistema apresenta informações consolidadas sobre profissionais, pacientes e atendimentos.
  3. Quando aplicável, o administrador filtra as informações por unidade e período.
* **Fluxos alternativos:** O administrador pode alterar ou limpar os filtros e consultar novamente.
* **Exceções:** Filtros inválidos: o sistema solicita correção. Usuários sem permissão não acessam o painel (RF-027).
* **Pós-condições:** As informações consolidadas são apresentadas conforme os filtros utilizados.

---

## 🏥 Módulo Operacional (Recepcionista)

### UC-10 — Cadastrar paciente
* **Requisitos relacionados:** RF-010.
* **Ator principal:** Recepcionista/atendente.
* **Objetivo:** Permitir o cadastro dos dados administrativos básicos de um novo paciente durante o processo de agendamento.
* **Pré-condições:** A recepcionista está autorizada a realizar o cadastro administrativo de pacientes.
* **Fluxo principal:**
  1. A recepcionista pesquisa o paciente conforme UC-11 antes de iniciar um novo cadastro.
  2. Se não houver cadastro correspondente, solicita o cadastro e informa nome completo e telefone; data de nascimento e e-mail são opcionais.
  3. O sistema valida os dados e sinaliza possíveis duplicidades pela coincidência de nome e telefone, considerando a data de nascimento quando informada.
  4. Após a revisão de possíveis duplicidades, o sistema cadastra o paciente com situação Ativo.
  5. O cadastro fica disponível para agendamento.
* **Fluxos alternativos:** Se houver possível duplicidade, a recepcionista revisa os registros encontrados e utiliza o cadastro existente quando corresponder ao paciente.
* **Exceções:** Dados obrigatórios ausentes ou inválidos: o sistema informa o motivo e não conclui o cadastro. / Possível duplicidade: a recepção revisa os registros; homônimos não são tratados automaticamente como a mesma pessoa (CA-005.5).
* **Pós-condições:** O paciente fica cadastrado como Ativo e disponível para agendamento (CA-005.6).

### UC-11 — Pesquisar paciente
* **Requisitos relacionados:** RF-011.
* **Ator principal:** Recepcionista/atendente.
* **Objetivo:** Permitir a localização de pacientes já cadastrados para reutilizar seus dados em novos agendamentos.
* **Pré-condições:** A recepcionista possui autorização para consultar os dados administrativos dos pacientes.
* **Fluxo principal:**
  1. A recepcionista solicita a pesquisa de um paciente.
  2. Informa os dados necessários para a pesquisa.
  3. O sistema pesquisa os cadastros existentes e sinaliza possíveis duplicidades.
  4. O sistema apresenta os registros encontrados e sua situação cadastral (Ativo ou Inativo).
* **Fluxos alternativos:** Se não houver registro correspondente, o sistema deverá permitir o cadastro de um novo paciente, conforme RF-010 e CA-005.2.
* **Exceções:** Permissão insuficiente: o sistema nega a pesquisa. Nenhuma correspondência é tratada pelo fluxo alternativo.
* **Pós-condições:** O cadastro localizado pode ser consultado; somente pacientes ativos podem receber novos agendamentos ou reagendamentos.

### UC-12 — Atualizar dados administrativos do paciente
* **Requisitos relacionados:** RF-012.
* **Ator principal:** Recepcionista/atendente.
* **Objetivo:** Permitir a atualização das informações administrativas autorizadas do paciente.
* **Pré-condições:** A recepcionista possui autorização para atualizar os dados administrativos do paciente. O cadastro do paciente está disponível para consulta.
* **Fluxo principal:**
  1. A recepcionista localiza o cadastro do paciente.
  2. Altera os dados administrativos para os quais possui autorização.
  3. O sistema registra as alterações.
  4. As informações atualizadas ficam disponíveis para consultas posteriores.
* **Fluxos alternativos:** Se desistir antes de salvar, o cadastro permanece inalterado.
* **Exceções:** A recepcionista não pode visualizar ou modificar registros profissionais de atendimento (CA-006.3). / Tentativas de acesso a informações profissionais sem autorização devem ser negadas (CA-006.4). / A recepcionista não pode alterar a situação cadastral do paciente (RN-024).
* **Pós-condições:** Os dados administrativos alterados ficam disponíveis para consultas posteriores.

### UC-13 — Gerenciar disponibilidade
* **Requisitos relacionados:** RF-013.
* **Ator principal:** Psicólogo.
* **Objetivo:** Permitir ao psicólogo cadastrar e alterar seus períodos de disponibilidade nas unidades às quais possui vínculo ativo.
* **Pré-condições:** O psicólogo possui vínculo ativo com a unidade na qual deseja cadastrar ou alterar a disponibilidade.
* **Fluxo principal:**
  1. O psicólogo solicita o gerenciamento de sua disponibilidade.
  2. Informa os períodos em que está disponível para atendimento.
  3. O sistema verifica a validade da disponibilidade.
  4. O sistema registra a disponibilidade cadastrada ou alterada.
* **Fluxos alternativos:** Se desistir da alteração antes de salvar, a disponibilidade anterior permanece válida.
* **Exceções:** O sistema deve impedir o cadastro de uma disponibilidade inválida, como horário final anterior ao horário inicial (CA-010.4).
* **Pós-condições:** A disponibilidade fica cadastrada ou atualizada. A alteração da disponibilidade não elimina automaticamente consultas já agendadas (CA-010.3).

### UC-14 — Consultar agenda do psicólogo
* **Requisitos relacionados:** RF-014.
* **Ator principal:** Psicólogo.
* **Objetivo:** Permitir ao psicólogo consultar sua agenda, incluindo horários disponíveis e consultas agendadas.
* **Pré-condições:** O psicólogo possui autorização para consultar sua própria agenda.
* **Fluxo principal:**
  1. O psicólogo solicita a consulta da agenda.
  2. O sistema apresenta seus horários disponíveis e suas consultas agendadas.
  3. A agenda permite identificar data, horário, unidade e paciente relacionados a cada consulta autorizada.
* **Fluxos alternativos:** Se não houver compromissos ou disponibilidades, o sistema apresenta a agenda sem registros para o período consultado.
* **Exceções:** O psicólogo não deve alterar diretamente consultas já agendadas por meio dessa função (CA-011.3).
* **Pós-condições:** A agenda do psicólogo é apresentada para consulta.

### UC-15 — Consultar disponibilidade para agendamento
* **Requisitos relacionados:** RF-015.
* **Ator principal:** Recepcionista/atendente.
* **Objetivo:** Permitir que a recepcionista consulte os horários disponíveis dos psicólogos nas respectivas unidades.
* **Pré-condições:** A recepcionista possui autorização para consultar as disponibilidades necessárias ao agendamento.
* **Fluxo principal:**
  1. A recepcionista seleciona uma unidade.
  2. O sistema apresenta os psicólogos vinculados à unidade.
  3. O sistema apresenta os períodos disponíveis de cada psicólogo.
  4. O sistema não apresenta como disponíveis os horários ocupados por agendamentos ativos.
* **Fluxos alternativos:** Se o horário desejado estiver indisponível, a recepcionista poderá solicitar horários alternativos (UC-30).
* **Exceções:** O sistema não apresenta horários fora da disponibilidade ou conflitantes (RF-020 e RF-021). / Usuários sem permissão não podem consultar disponibilidades ou sugestões (CA-019.5).
* **Pós-condições:** Os horários disponíveis ficam apresentados para consulta e utilização no agendamento.

### UC-16 — Realizar agendamento
* **Requisitos relacionados:** RF-016, RF-020, RF-021, RF-022 e RF-036.
* **Ator principal:** Recepcionista/atendente.
* **Objetivo:** Registrar uma consulta relacionando paciente, psicólogo, unidade, data e horário.
* **Pré-condições:** A recepcionista está autenticada e possui permissão para agendar. O paciente está cadastrado e ativo ou será cadastrado durante o processo. O psicólogo possui vínculo ativo com a unidade e disponibilidade cadastrada.
* **Fluxo principal:**
  1. A recepcionista acessa a funcionalidade de agendamento.
  2. Pesquisa o paciente conforme UC-11 e seleciona o cadastro correspondente.
  3. Seleciona o psicólogo, a unidade, a data e o horário desejados.
  4. O sistema verifica os dados obrigatórios, a situação ativa do paciente e o vínculo ativo do psicólogo com a unidade.
  5. O sistema verifica a disponibilidade e a ausência de conflito com outro agendamento ativo do mesmo psicólogo.
  6. Se todas as validações forem atendidas, o sistema registra o agendamento na situação Agendado.
  7. Se ainda não existir vínculo paciente–psicólogo, o sistema cria o vínculo na mesma transação do agendamento.
  8. O sistema atualiza a agenda e registra a auditoria; se alguma gravação falhar, a transação é revertida.
  9. O sistema informa que o agendamento foi concluído.
* **Fluxos alternativos:**
  * **FA-01** — Paciente ainda não cadastrado: a recepcionista realiza o UC-10 e retorna à seleção.
  * **FA-02** — Dados incorretos: a recepcionista corrige as informações e solicita novamente a conclusão.
  * **FA-03** — Horário indisponível ou conflitante: a recepcionista pode solicitar sugestões conforme UC-30, escolher uma opção e retornar à validação. Nenhuma sugestão reserva horário automaticamente.
  * **FA-04** — Reenvio da mesma solicitação já concluída: o sistema recupera o resultado original sem duplicar o agendamento (RNF-011).
* **Exceções:**
  * **E-01** — Dados necessários não definidos: o agendamento não é concluído (CA-008.1).
  * **E-02** — Vínculo profissional inválido: a operação é recusada (CA-008.2).
  * **E-03** — Indisponibilidade ou conflito: o sistema não reserva o horário e informa o motivo (CA-008.3 e CA-008.4).
  * **E-04** — Paciente inativo: o sistema impede o agendamento e informa o motivo (CA-008.8).
  * **E-05** — Permissão insuficiente ou falha de gravação: nenhuma alteração parcial é mantida.
* **Pós-condições:** O agendamento fica registrado na situação Agendado; o horário deixa de aparecer como disponível.
