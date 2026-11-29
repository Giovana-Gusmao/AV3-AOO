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
- **CA-003.4** — Os dados exibidos no painel deverão refletir as informações
