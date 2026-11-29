# Diagrama de Casos de Uso

## 1. Objetivo

O Diagrama de Casos de Uso tem como objetivo representar as funcionalidades do sistema de gerenciamento da clínica de psicologia e demonstrar como os diferentes atores interagem com a plataforma. A modelagem permite identificar as responsabilidades de cada perfil de usuário e as funcionalidades disponíveis para cada um.

## 2. Descrição

O diagrama está organizado em três partes, representando os atores Administrador, Recepcionista e Psicólogo, dentro do contexto da plataforma.

O **Administrador** possui acesso às funcionalidades de autenticação, gerenciamento de usuários, ativação e bloqueio de usuários, gerenciamento de perfis e permissões, gerenciamento de unidades e profissionais, vinculação de psicólogos às unidades, consulta de profissionais por unidade, visualização do painel geral e consulta de auditoria. Também estão representadas as funcionalidades de gerenciamento de áreas de atuação e associação dessas áreas aos psicólogos.

O **Recepcionista** possui acesso à autenticação e às funcionalidades relacionadas ao gerenciamento administrativo dos pacientes e dos agendamentos. Entre elas estão cadastrar e pesquisar pacientes, atualizar dados administrativos, consultar disponibilidade para agendamento, realizar agendamentos, confirmar, cancelar e reagendar consultas. O diagrama também apresenta a funcionalidade de registrar não comparecimento.

O **Psicólogo** possui acesso à autenticação, ao gerenciamento de sua disponibilidade, à consulta de sua agenda, à consulta de pacientes vinculados, ao registro de atendimentos, à consulta do histórico de atendimento e à correção de registros de atendimento.

Além das associações entre os atores e os casos de uso, o diagrama apresenta relacionamentos entre funcionalidades, utilizando os mecanismos de inclusão (include) e extensão (extend), para representar dependências e comportamentos complementares entre determinados casos de uso.

## 3. Finalidade

A representação permite visualizar a divisão das funcionalidades entre os diferentes perfis de usuário, contribuindo para a compreensão do escopo do sistema e das responsabilidades de cada ator. O diagrama também serve como referência para o desenvolvimento e a validação das funcionalidades, mantendo a relação entre os casos de uso, os requisitos e as regras de negócio.
