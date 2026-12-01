### Atores e Fronteira do Sistema

**Objetivo do Artefato:**
Estes três diagramas de casos de uso (Recepcionista, Psicólogo e Administrador) têm como objetivo delimitar o escopo funcional da plataforma de gestão para organizações de psicologia, identificando o que cada ator pode fazer dentro do sistema (a fronteira do sistema). Eles servem como um contrato visual das responsabilidades de cada perfil.

**Como Ler os Diagramas:**
* **Atores (bonecos):** Representam os perfis de usuário (Recepcionista, Psicólogo e Administrador). O administrador herda as permissões gerais, por isso tem o maior número de casos de uso.
* **Casos de Uso (elipses):** As funcionalidades (UC-01 a UC-30) estão nomeadas com seus respectivos identificadores, mantendo o padrão da matriz de rastreabilidade.
* **Relações `<<include>>` (seta tracejada apontando para o UC incluído):** Indica uma dependência obrigatória. Por exemplo, para "Realizar agendamento" (UC-16), o sistema obrigatoriamente precisa executar "Consultar disponibilidade" (UC-15) e "Pesquisar paciente" (UC-11).
* **Relações `<<extend>>` (seta tracejada apontando para o UC base):** Indica um comportamento opcional ou de exceção. Por exemplo, o "Sugerir horários alternativos" (UC-30) só ocorre (estende) se houver uma falha no fluxo principal de agendamento ou reagendamento (quando o horário não está disponível).

---

**1. Recepcionista**

* **Relação com o Sistema:** Foca no fluxo operacional diário e no atendimento ao paciente. A recepcionista gerencia a linha de frente (cadastro, agendamento, cancelamento, reagendamento) e o sistema garante as regras de negócio por trás (ex: não permitir conflito de horários e sugerir alternativas sem reservar automaticamente).

---

**2. Psicólogo**

* **Relação com o Sistema:** Foca na atuação clínica e na gestão de sua própria rotina. O psicólogo gerencia a disponibilidade, consulta sua agenda (sem poder alterá-la por aqui), acessa apenas os pacientes que possuem vínculo e registra/corrige os atendimentos com versionamento de histórico.

---

**3. Administrador**

* **Relação com o Sistema:** Foca na gestão estrutural e na segurança do negócio. O administrador gerencia os usuários, permissões, unidades, áreas de atuação e tem acesso à auditoria do sistema, mas sem acesso ao conteúdo clínico dos atendimentos (garantindo a privacidade/RN-007).

---

**Rastreabilidade:** 
Todos os UCs presentes nestes diagramas estão mapeados na matriz (`AV3_MTZ_01`) e ligados aos Requisitos Funcionais (RF), Regras de Negócio (RN) e às especificações textuais detalhadas no Apêndice B do dossiê.
