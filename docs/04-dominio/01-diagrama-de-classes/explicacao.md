### Diagrama de Classes — Modelo de Domínio

**Objetivo do Artefato:**
Este diagrama tem como objetivo representar a estrutura estática do sistema, definindo as classes de domínio, seus atributos, operações (métodos), visibilidades e os relacionamentos (associações, heranças e multiplicidades) entre elas. Ele serve como o projeto base para a implementação das regras de negócio e do banco de dados.

**Como Ler o Diagrama:**
* **Organização do Diagrama:** O modelo foi dividido visualmente em blocos lógicos: *Usuários e controle de acesso* (esquerda), *Estrutura organizacional e vínculos* (centro superior), *Agenda, paciente e atendimento* (centro/baixo) e *Serviços de aplicação e apoio* (direita).
* **Classes e Visibilidade:** Os retângulos representam as classes. Os sinais `-` indicam atributos/métodos privados e `+` indicam públicos. A classe `Usuario` é abstrata (em itálico), servindo de base para `Administrador`, `Recepcionista` e `Psicologo`.
* **Herança (seta com triângulo vazio):** Indica que as classes filhas herdam os atributos e métodos da classe pai. Por exemplo, `Administrador` herda de `Usuario`. O mesmo ocorre com as interfaces `RepositorioAgendamento` e `RepositorioPaciente`, que são implementadas na camada de persistência.
* **Multiplicidades:** Os números nas extremidades das linhas (1, 0..*, 1..*) indicam a quantidade de instâncias permitidas na relação. Exemplo: Um `Psicologo` pode ter vários (`1..*`) `VinculoProfissional`, mas um `VinculoProfissional` pertence a apenas um (`1`) `Psicologo`.

**Relação com o Sistema:**
* **Separação de Responsabilidades:** O diagrama reflete a arquitetura em camadas. As classes de domínio (`Paciente`, `Agendamento`) não acessam o banco diretamente; elas são orquestradas pelas classes de serviço (`ControladorAgendamentos`, `ServicoAtendimento`), que aplicam as regras de negócio.
* **Regras de Negócio e Integridade:** 
  * A classe `Agendamento` possui o atributo `chaveIdempotencia`, garantindo que requisições duplicadas não criem duas consultas (RNF-011).
  * O relacionamento entre `Psicologo` e `AreaAtuacao` é feito por uma classe de associação, refletindo a RN-022 (associação sem duplicidade).
  * A classe `VersaoAtendimento` está ligada a `Atendimento` por composição, garantindo o versionamento e a preservação do histórico (RN-018).
* **Padrão de Projeto:** O uso da classe `Horario` (um Value Object) ajuda a encapsular a lógica de datas e horas, enquanto as interfaces de repositório demonstram a aplicação do padrão Repository para isolar a persistência.
* **Segurança e Auditoria:** A classe `RegistroAuditoria` está mapeada para registrar qualquer operação relevante, e a classe `Permissao` controla o que cada `Perfil` pode fazer, atendendo às regras de segurança (QA-01).
