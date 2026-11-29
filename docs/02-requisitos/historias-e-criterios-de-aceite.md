# Histórias de usuário e critérios de aceite

## HU-001 — Gerenciamento de usuários e acessos

**História de usuário:**

Como administrador, quero cadastrar, atualizar, ativar e bloquear usuários e definir seus perfis e permissões, para controlar quem pode acessar cada informação e funcionalidade da plataforma.

**Requisitos relacionados:** RF-002, RF-003, RF-004 e RF-027.

**Critérios de aceite:**

- **CA-001.1** — O administrador deverá conseguir cadastrar um usuário informando os dados obrigatórios definidos pelo sistema.
- **CA-001.2** — O sistema não deverá permitir a criação de usuários com identificador de acesso já utilizado por outra conta.
- **CA-001.3** — O administrador deverá conseguir atribuir e alterar perfis e permissões de um usuário.
- **CA-001.4** — Após o bloqueio de um usuário, o sistema deverá impedir novas autenticações e revogar sessões ativas, negando novas operações protegidas por essas sessões.
- **CA-001.5** — Usuários sem a permissão correspondente não deverão conseguir acessar funcionalidades restritas, mesmo por tentativa de acesso direto.

## HU-002 — Gestão das unidades e profissionais

**História de usuário:**

Como administrador, quero cadastrar unidades, manter os dados profissionais dos psicólogos e visualizar quais profissionais estão vinculados a cada unidade, para manter uma visão organizada da estrutura da organização.

**Requisitos relacionados:** RF-005, RF-006, RF-007 e RF-008.

**Critérios de aceite:**

- **CA-002.1** — O administrador deverá conseguir cadastrar uma nova unidade informando os dados obrigatórios.
- **CA-002.2** — O administrador deverá conseguir consultar os profissionais vinculados a cada unidade.
- **CA-002.3** — Um mesmo psicólogo poderá possuir vínculo com mais de uma unidade.
- **CA-002.4** — O encerramento de um vínculo profissional não deverá excluir seu histórico.
- **CA-002.5** — O sistema não deverá permitir vínculo duplicado ativo entre o mesmo psicólogo e a mesma unidade.
- **CA-002.6** — O administrador deverá conseguir cadastrar e atualizar os dados de identificação profissional e o CRP dos psicólogos.
- **CA-002.7** — Somente o administrador autorizado poderá criar, alterar ou encerrar vínculos profissionais entre psicólogos e unidades.

## HU-003 — Visão geral da operação

**História de usuário:**

Como administrador, quero visualizar informações consolidadas sobre profissionais, pacientes e atendimentos, com possibilidade de filtragem por unidade e período, para acompanhar rapidamente o funcionamento da organização.

**Requisitos relacionados:** RF-009.

**Critérios de aceite:**

- **CA-003.1** — O painel deverá apresentar informações consolidadas sobre profissionais, pacientes e atendimentos.
- **CA-003.2** — O administrador deverá conseguir filtrar as informações por unidade quando aplicável.
- **CA-003.3** — O administrador deverá conseguir selecionar um período para consultar dados relacionados aos atendimentos.
- **CA-003.4** — Os dados exibidos no painel deverão refletir as informações registradas no sistema.

## HU-004 — Consulta de auditoria

**História de usuário:**

Como administrador, quero consultar os registros das operações relevantes realizadas na plataforma, para identificar alterações, responsáveis e momentos em que determinadas ações ocorreram.

**Requisitos relacionados:** RF-028 e RF-029.

**Critérios de aceite:**

- **CA-004.1** — O administrador deverá conseguir consultar os registros de auditoria autorizados.
- **CA-004.2** — Cada registro deverá identificar, no mínimo, o usuário responsável, a ação realizada e a data/hora da operação.
- **CA-004.3** — Usuários sem permissão de auditoria não deverão conseguir acessar esses registros.
- **CA-004.4** — Alterações relevantes em dados administrativos ou profissionais deverão gerar registro de auditoria quando previsto pelas regras do sistema.

## HU-005 — Cadastro e localização de pacientes

**História de usuário:**

Como recepcionista, quero cadastrar um novo paciente ou localizar um cadastro já existente, para utilizar suas informações no processo de agendamento sem criar registros duplicados desnecessariamente.

**Requisitos relacionados:** RF-010 e RF-011.

**Critérios de aceite:**

- **CA-005.1** — A recepcionista deverá conseguir pesquisar pacientes já cadastrados antes de criar um novo cadastro.
- **CA-005.2** — O sistema deverá permitir o cadastro de um novo paciente quando não houver registro correspondente.
- **CA-005.3** — Para concluir o cadastro administrativo de um paciente, o sistema deverá exigir, no mínimo, nome completo e telefone de contato.
- **CA-005.4** — Após o cadastro, o paciente deverá estar disponível para utilização no processo de agendamento.
- **CA-005.5** — O sistema deverá adotar validações que reduzam a criação desnecessária de cadastros duplicados.

## HU-006 — Atualização dos dados administrativos do paciente

**História de usuário:**

Como recepcionista, quero atualizar os dados administrativos autorizados de um paciente, para manter suas informações de contato atualizadas sem acessar informações profissionais dos atendimentos.

**Requisitos relacionados:** RF-012 e RF-027.

**Critérios de aceite:**

- **CA-006.1** — A recepcionista deverá conseguir alterar somente os dados administrativos do paciente para os quais possuir autorização.
- **CA-006.2** — As alterações realizadas deverão ficar disponíveis nas consultas posteriores do cadastro.
- **CA-006.3** — A recepcionista não deverá conseguir visualizar ou modificar registros profissionais de atendimento.
- **CA-006.4** — Tentativas de acesso a informações profissionais sem autorização deverão ser negadas pelo sistema.

## HU-007 — Consulta de disponibilidade

**História de usuário:**

Como recepcionista, quero visualizar no próprio sistema os horários disponíveis dos psicólogos em cada unidade, para realizar agendamentos sem precisar consultar agendas ou ferramentas externas.

**Requisitos relacionados:** RF-015, RF-020 e RF-021.

**Critérios de aceite:**

- **CA-007.1** — A recepcionista deverá conseguir selecionar uma unidade e visualizar os psicólogos vinculados a ela.
- **CA-007.2** — O sistema deverá apresentar os períodos disponíveis de cada psicólogo para a unidade selecionada.
- **CA-007.3** — Horários já ocupados por agendamentos ativos não deverão aparecer como disponíveis.
- **CA-007.4** — As informações de disponibilidade deverão poder ser consultadas sem necessidade de ferramenta externa.

## HU-008 — Realização do agendamento

**História de usuário:**

Como recepcionista, quero selecionar paciente, psicólogo, unidade, data e horário disponíveis, para registrar uma consulta de forma centralizada e evitar conflitos de agenda.

**Requisitos relacionados:** RF-016, RF-020, RF-021 e RF-022.

**Critérios de aceite:**

- **CA-008.1** — O agendamento somente poderá ser concluído quando paciente, psicólogo, unidade, data e horário estiverem definidos.
- **CA-008.2** — O psicólogo selecionado deverá possuir vínculo ativo com a unidade escolhida.
- **CA-008.3** — O horário selecionado deverá estar dentro da disponibilidade cadastrada pelo psicólogo naquela unidade.
- **CA-008.4** — O sistema deverá impedir agendamento em horário conflitante com outro agendamento ativo do mesmo psicólogo.
- **CA-008.5** — Após a conclusão, a consulta deverá aparecer na agenda do psicólogo e o horário correspondente não deverá permanecer disponível.
- **CA-008.6** — Se for o primeiro agendamento válido entre aquele paciente e psicólogo, o vínculo entre ambos deverá ser criado conforme as regras definidas.
- **CA-008.7** — O sistema deverá permitir que um mesmo paciente possua vínculos autorizados com diferentes psicólogos.

## HU-009 — Manutenção dos agendamentos

**História de usuário:**

Como recepcionista, quero confirmar, cancelar ou reagendar consultas já cadastradas, além de registrar o não comparecimento do paciente quando permitido, para manter a agenda atualizada de acordo com as necessidades dos pacientes e profissionais.

**Requisitos relacionados:** RF-017, RF-018, RF-019 e RF-030.

**Critérios de aceite:**

- **CA-009.1** — A recepcionista deverá conseguir confirmar um agendamento existente.
- **CA-009.2** — A recepcionista deverá conseguir cancelar um agendamento permitido pelas regras do sistema.
- **CA-009.3** — A recepcionista deverá conseguir reagendar uma consulta para outro horário válido.
- **CA-009.4** — Um reagendamento deverá passar novamente pelas validações de unidade, vínculo, disponibilidade e conflito de horário.
- **CA-009.5** — Todo agendamento deverá possuir uma situação válida entre Agendado, Confirmado, Realizado, Cancelado ou Não Compareceu.
- **CA-009.6** — A recepcionista deverá conseguir registrar o não comparecimento do paciente em uma consulta elegível, atualizando sua situação para Não Compareceu.
- **CA-009.7** — Ao reagendar uma consulta, o sistema deverá preservar o histórico da alteração e a consulta resultante deverá retornar à situação Agendado, podendo ser confirmada posteriormente.

## HU-010 — Gerenciamento da disponibilidade

**História de usuário:**

Como psicólogo, quero cadastrar e alterar os períodos em que estou disponível para atendimento em cada unidade em que atuo, para manter minha disponibilidade profissional atualizada.

**Requisitos relacionados:** RF-013.

**Critérios de aceite:**

- **CA-010.1** — O psicólogo deverá conseguir cadastrar períodos de disponibilidade apenas para unidades com as quais possua vínculo ativo.
- **CA-010.2** — O psicólogo deverá conseguir alterar sua disponibilidade futura.
- **CA-010.3** — A alteração da disponibilidade não deverá eliminar automaticamente consultas já agendadas.
- **CA-010.4** — O sistema deverá impedir o cadastro de uma disponibilidade inválida, como horário final anterior ao horário inicial.

## HU-011 — Consulta da própria agenda

**História de usuário:**

Como psicólogo, quero consultar em um único ambiente meus horários e consultas agendadas, para organizar minha rotina de atendimentos sem precisar recorrer a outras ferramentas.

**Requisitos relacionados:** RF-014.

**Critérios de aceite:**

- **CA-011.1** — O psicólogo deverá conseguir consultar seus próprios agendamentos.
- **CA-011.2** — A agenda deverá permitir identificar data, horário, unidade e paciente relacionados a cada consulta autorizada.
- **CA-011.3** — O psicólogo não deverá conseguir alterar diretamente consultas já agendadas por meio dessa função.
- **CA-011.4** — Alterações de cancelamento, reagendamento e registro de ausência deverão ser realizadas pela recepcionista/atendente autorizada.

## HU-012 — Consulta de pacientes vinculados

**História de usuário:**

Como psicólogo, quero visualizar somente os pacientes aos quais possuo vínculo autorizado, para acessar as informações necessárias ao atendimento respeitando as regras de acesso da organização.

**Requisitos relacionados:** RF-023 e RF-027.

**Critérios de aceite:**

- **CA-012.1** — O psicólogo deverá conseguir visualizar os pacientes com os quais possuir vínculo autorizado.
- **CA-012.2** — Pacientes sem vínculo autorizado com o psicólogo não deverão ter seus registros profissionais disponibilizados a ele.
- **CA-012.3** — O encerramento de um vínculo deverá preservar o histórico correspondente.
- **CA-012.4** — O acesso às informações deverá respeitar também as permissões atribuídas ao usuário.

## HU-013 — Registro do atendimento

**História de usuário:**

Como psicólogo, quero registrar informações detalhadas referentes a uma consulta realizada, para manter documentado o acompanhamento profissional daquele paciente.

**Requisitos relacionados:** RF-024 e RF-031.

**Critérios de aceite:**

- **CA-013.1** — O psicólogo somente deverá conseguir registrar atendimento relacionado a uma consulta efetivamente realizada.
- **CA-013.2** — O atendimento deverá permanecer associado ao psicólogo e ao paciente correspondentes.
- **CA-013.3** — O sistema deverá permitir o preenchimento das informações profissionais previstas para o registro do atendimento.
- **CA-013.4** — Após salvo, o atendimento deverá integrar o histórico correspondente do paciente.
- **CA-013.5** — Usuários administrativos sem autorização profissional não deverão conseguir visualizar o conteúdo detalhado do atendimento.
- **CA-013.6** — Após a conclusão válida do registro do atendimento pelo psicólogo responsável, o sistema deverá atualizar automaticamente o agendamento correspondente para Realizado.

## HU-014 — Consulta do histórico de atendimentos

**História de usuário:**

Como psicólogo, quero consultar cronologicamente os registros detalhados dos atendimentos dos meus pacientes vinculados, para acompanhar o histórico das consultas realizadas.

**Requisitos relacionados:** RF-025.

**Critérios de aceite:**

- **CA-014.1** — O psicólogo deverá conseguir acessar o histórico dos pacientes aos quais possuir autorização.
- **CA-014.2** — Os atendimentos deverão ser apresentados de maneira cronológica.
- **CA-014.3** — Cada item do histórico deverá permitir acesso às informações detalhadas correspondentes àquele atendimento.
- **CA-014.4** — O sistema não deverá disponibilizar ao psicólogo histórico profissional de pacientes para os quais não possua vínculo ou autorização adequada.

## HU-015 — Correção de registro de atendimento

**História de usuário:**

Como psicólogo, quero corrigir um registro de atendimento sob minha responsabilidade quando necessário, para manter a informação correta sem perder a rastreabilidade das alterações efetuadas.

**Requisitos relacionados:** RF-026 e RF-028.

**Critérios de aceite:**

- **CA-015.1** — O psicólogo deverá conseguir corrigir registros de atendimento sob sua responsabilidade quando autorizado.
- **CA-015.2** — A correção não deverá eliminar a rastreabilidade da versão ou alteração anterior.
- **CA-015.3** — O sistema deverá registrar quem efetuou a alteração e quando ela ocorreu.
- **CA-015.4** — Outro psicólogo sem autorização sobre aquele atendimento não deverá conseguir modificar o registro.
- **CA-015.5** — Após a correção, a versão vigente deverá ser apresentada normalmente no histórico, mantendo-se a rastreabilidade da alteração.

## HU-016 — Autenticação do usuário

**História de usuário:**

Como administrador, psicólogo ou recepcionista, quero acessar a plataforma utilizando minhas credenciais individuais, para utilizar as funcionalidades autorizadas ao meu perfil.

**Requisitos relacionados:** RF-001 e RF-027.

**Critérios de aceite:**

- **CA-016.1** — O sistema deverá permitir a autenticação de usuários ativos com credenciais válidas.
- **CA-016.2** — O sistema deverá negar a autenticação quando as credenciais forem inválidas.
- **CA-016.3** — Usuários bloqueados ou inativos não deverão conseguir se autenticar.
- **CA-016.4** — Após a autenticação, o usuário poderá acessar somente as funcionalidades autorizadas.

## HU-017 — Gestão de áreas de atuação

**História de usuário:**

Como administrador, quero manter o catálogo de áreas de atuação e associá-las aos psicólogos, para garantir que os perfis profissionais representem corretamente as diferentes áreas em que atuam.

**Requisitos relacionados:** RF-032, RF-033 e RF-006.

**Critérios de aceite:**

- **CA-017.1** — O administrador deverá conseguir cadastrar, consultar e atualizar as áreas de atuação disponíveis na plataforma.
- **CA-017.2** — O administrador deverá conseguir associar uma ou mais áreas de atuação a um psicólogo.
- **CA-017.3** — O sistema deverá impedir associação duplicada da mesma área de atuação ao mesmo psicólogo.
- **CA-017.4** — O sistema deverá impedir a ativação do perfil profissional de um psicólogo que não possua pelo menos uma área de atuação associada.
- **CA-017.5** — O sistema deverá impedir que um psicólogo com perfil profissional ativo fique sem qualquer área de atuação associada.
