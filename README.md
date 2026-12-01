<h1 align="center">  Plataforma de Gestão para Organizações de Psicologia</h1>

<p align="center">
  <strong>AV3 • Análise Orientada a Objetos</strong>
</p>

<p align="center">
  Ciência da Computação — Centro Universitário Jorge Amado (UNIJORGE)
</p>

--------------------------------------------------------------------------

### 📌 Sobre o projeto:

Este projeto foi desenvolvido como parte da avaliação AV3 da disciplina de Análise Orientada a Objetos. Seu objetivo é transformar um problema real relacionado à gestão de serviços de profissionais de Psicologia em uma modelagem orientada a objetos consistente, verificável e suficientemente detalhada para orientar uma futura implementação.

A proposta consiste na modelagem de uma Plataforma de Gestão de Psicologia, considerando aspectos como gerenciamento de usuários, profissionais, unidades, pacientes, agendamentos e registros de atendimentos.

--------------------------------------------------------------------------

### ⚠️ Problema:

Como modelar uma plataforma flexível e segura para profissionais de Psicologia, garantindo que os requisitos, regras de negócio, diagramas, dados e critérios de qualidade representem de forma consistente o mesmo sistema?

--------------------------------------------------------------------------

### 🎯 Objetivo:

Desenvolver a modelagem de uma plataforma de gestão voltada para clínicas e profissionais de Psicologia, aplicando os conceitos de Análise Orientada a Objetos e utilizando técnicas de especificação e modelagem de sistemas.

O trabalho busca garantir a coerência entre os requisitos levantados, as regras de negócio, os modelos UML e as demais definições necessárias para uma futura implementação.

--------------------------------------------------------------------------

### 👥 Usuários e stakeholders:

A plataforma considera três perfis com interação direta:

| Usuário | Responsabilidade |
|---|---|
| Administrador | Responsável pelo gerenciamento de usuários, perfis, permissões, unidades, profissionais e áreas de atuação, além da consulta ao painel geral e à auditoria. |
| Psicólogo | Responsável por gerenciar sua disponibilidade, consultar sua agenda e pacientes vinculados, registrar atendimentos e consultar históricos autorizados. |
| Recepcionista | Responsável pelo cadastro e atualização de dados administrativos dos pacientes, consulta de disponibilidade e gerenciamento dos agendamentos. |

**OBS:** O paciente também é considerado stakeholder, pois é diretamente afetado pelos serviços e pelo tratamento de suas informações, mas não possui acesso direto à plataforma nesta versão.

--------------------------------------------------------------------------

### ⚙️ Funcionalidades do sistema: 

O sistema contempla as seguintes funcionalidades, organizadas de acordo com os perfis de acesso:

**👨‍💼 Administrador:**

° Visualizar e gerenciar unidades

° Visualizar usuários e profissionais cadastrados

° Identificar a quais unidades cada profissional está vinculado

° Controlar usuários, perfis e permissões

° Ativar e bloquear acessos

° Cadastrar, consultar e associar áreas de atuação aos psicólogos

° Acompanhar informações gerais da operação que estejam previstas no sistema

--------------------------------------------------------------------------

**📋 Recepcionista/Atendente:**

° Acesso somente às funções administrativas necessárias para realizar
os agendamentos

° No primeiro contato de um novo paciente, ela poderá informar os dados administrativos
básicos necessários e, a partir deles, o sistema criará o cadastro do paciente

° Consultar a agenda e a disponibilidade dos profissionais para realizar a
marcação da consulta sem precisar acessar outra ferramenta

° Poderá confirmar, cancelar e reagendar consultas e também registrar o não comparecimento do paciente

--------------------------------------------------------------------------

**🧠 Psicólogo:**

° Gerenciar sua própria disponibilidade de agenda

° Consultar os compromissos já agendados

° Acesso aos pacientes aos quais estiver autorizado

° Poderá realizar registros estruturados dos atendimentos, mantendo o histórico relacionado a cada paciente

° Não deverá possuir acesso administrativo geral da organização

--------------------------------------------------------------------------

**🔒 Validações e controle do sistema:**

° Validação da disponibilidade antes da realização de agendamentos

° Prevenção de conflitos de horários

° Criação de vínculo entre paciente e psicólogo no primeiro agendamento válido

° Atualização automática da situação da consulta após o registro do atendimento

° Registro de operações relevantes para auditoria

--------------------------------------------------------------------------


### 📐 Diagramas:

| Diagrama/Modelo | Descrição |
|---|---|
| Diagrama de Contexto | Apresenta os limites do sistema, os atores envolvidos e suas interações com o ambiente externo. |
| Diagrama de Casos de Uso | Representa os atores, as funcionalidades do sistema e os relacionamentos entre os casos de uso. |
| Diagrama de Classes de Domínio | Apresenta as classes do sistema, seus atributos, operações e relacionamentos. |
| Diagrama de Objetos | Representa instâncias das classes e seus relacionamentos em um cenário específico. |
| Diagramas de Sequência | Demonstram a troca de mensagens entre os objetos durante a execução de casos de uso. |
| Diagrama de Comunicação | Representa a colaboração e a troca de mensagens entre os objetos envolvidos em um cenário. |
| Diagrama de Atividades | Descreve os fluxos de atividades, decisões e responsabilidades dos processos do sistema. |
| Máquina de Estados | Representa os estados de uma entidade e as transições possíveis durante seu ciclo de vida. |
| Diagrama de Pacotes | Apresenta a organização lógica do sistema em pacotes e suas dependências. |
| Diagrama de Componentes | Representa os componentes da solução, suas interfaces e dependências. |
| Diagrama de Implantação | Apresenta os nós, artefatos e o ambiente de execução do sistema. |
| Modelo de Persistência (DER) | Representa as entidades, tabelas, chaves, cardinalidades e restrições do banco de dados. |

--------------------------------------------------------------------------

### 📚 Artefatos desenvolvidos:
- Análise de negócios e levantamento de requisitos
- Requisitos funcionais e não funcionais
- Regras de negócio
- Diagramas
- Especificações textuais dos casos de uso
- Matriz de atores × funcionalidades
- Modelagem de dados
- Documentação e critérios de qualidade do sistema
- Matriz de rastreabilidade
--------------------------------------------------------------------------

### 📁 Organização do repositório

O repositório está organizado em pastas para facilitar a localização dos documentos, diagramas, modelos e demais entregáveis desenvolvidos durante o projeto.

# Estrutura da Documentação

```text
AV3-AOO/
│
├── docs/
│   │
│   ├── 01-contexto/
│   │   ├── DIAGRAMA DE CONTEXTO (1).png
│   │   └── Requisitos_Final (1).pdf
│   │
│   ├── 02-requisitos/
│   │   ├── matriz-de-atores-e-funcionalidades/
│   │   │   ├── Matriz_Atores_Funcionalidades.pdf
│   │   │   └── matriz-de-atores-e-funcionalidades.md
│   │   ├── historias-e-criterios-de-aceite.md
│   │   ├── regras-de-negocio.md
│   │   ├── requisitos-funcionais.md
│   │   └── requisitos-nao-funcionais.md
│   │
│   ├── 03-casos-de-uso/
│   │   ├── diagramas/
│   │   │   ├── 01-diagrama-de-casos-de-uso/
│   │   │   │   ├── diagramas de casos de uso (PDF/PNG)
│   │   │   │   └── editavel.md
│   │   └── especificacoes-textuais/
│   │       └── especificacoes-casos-de-uso.md
│   │
│   ├── 04-dominio/
│   │   ├── 01-diagrama-de-classes/
│   │   │   ├── diagrama de classes (PDF/PNG)
│   │   │   └── editavel.md
│   │   └── 02-diagrama-de-objetos/
│   │       ├── diagrama de objetos (PDF/PNG)
│   │       └── editavel.md
│   │
│   ├── 05-comportamento/
│   │   ├── 01-diagrama-de-sequencia/
│   │   │   ├── Sequência - agendamento.png
│   │   │   ├── Sequência - atendimento.png
│   │   │   ├── Sequência - cancelamento.png
│   │   │   └── editavel.md
│   │   ├── 02-diagrama-de-atividades/
│   │   │   ├── diagrama de atividades (PDF/PNG)
│   │   │   └── editavel.md
│   │   ├── 03-diagrama-de-maquina-de-estados/
│   │   │   ├── diagrama de máquina de estados (PDF/PNG)
│   │   │   └── editavel.md
│   │   └── 04-diagrama-de-comunicacao/
│   │       ├── diagrama de comunicação (PDF/PNG)
│   │       └── editavel.md
│   │
│   ├── 06-arquitetura/
│   │   ├── 01-diagrama-de-pacotes/
│   │   │   ├── diagrama_pacotes (1).pdf
│   │   │   └── editavel.md
│   │   ├── 02-diagrama-de-componentes/
│   │   │   ├── diagrama_componentes (1).pdf
│   │   │   └── editavel.md
│   │   ├── 03-diagrama-de-implantacao/
│   │   │   ├── diagrama_implantacao (1).pdf
│   │   │   └── editavel.md
│   │   └── Arquitetura_Final.pdf
│   │
│   ├── 07-persistencia/
│   │   ├── DER_Logico.pdf
│   │   └── Persistencia_e_Dados_Final.pdf
│   │
│   ├── 08-qualidade-normas/
│   │   ├── AV3_QUA_01_QualidadeNormas...
│   │   ├── AV3_QUA_02_TestesConceituais...
│   │   └── README.md
│   │
│   ├── 09-rastreabilidade/
│   │   ├── Matriz-rastreabilidade-completa...
│   │   └── Matriz-rastreabilidade-resumo...
│   │
│   ├── 10-dossie/
│   │   ├── Dossie_AV3_Final_Atualizado.pdf
│   │   ├── Dossie_AV3_Final_Atualizado...
│   │   └── README.md
│   │
│   ├── 11-pitch/
│   │   ├── README.md
│   │   └── roteiro.md
│   │
│   ├── 12-relatorio-participacao.md
│   │
│   ├── bonus/
│   │
│   └── README.md
│
└── README.md
```

```

**Observação:** alguns nomes de arquivos aparecem cortados nas capturas de tela. Por isso, mantive reticências nesses casos, em vez de inventar o restante do nome. Também não incluí `explicacao.md` e `exportacao.md` em todas as pastas porque não consegui confirmar visualmente todos esses arquivos na estrutura atual.



### Organização dos documentos

- **Dossiê de Modelagem:** reúne a documentação completa da modelagem do sistema.
- **Análise de Negócios e Requisitos:** apresenta o levantamento do problema, objetivos e requisitos.
- **Especificações e Matrizes:** reúne as especificações dos casos de uso e a matriz de atores e funcionalidades.
- **Diagramas:** contém os arquivos-fonte e as exportações dos diagramas desenvolvidos.
- **Persistência:** reúne os modelos e documentos relacionados ao banco de dados.
- **Qualidade e Normas:** apresenta os documentos referentes à qualidade de software e às normas utilizadas.
- **Vídeo-Pitch:** disponibiliza as informações e o acesso ao vídeo de apresentação do projeto.

--------------------------------------------------------------------------

### 👨‍💻 Equipe:

| Integrante | RA | Função |
|---|---|---|
| Andrei Kevin Rodrigues Bispo | 2250110513 | Analista de Requisitos e Negócio |
| Giovana Gusmão Santos | 2250105975 | Casos de Uso e Modelagem Comportamental |
| Paulo Henrique Leal Azevedo | 2250100092 | Qualidade, Rastreabilidade e Integração |
| Pedro Henrique Oliveira do Nascimento | 2250100010 | Arquiteto de Software e Dados |
| Saulo Rafael Almeida de Freitas  | 2250103341 | Projetista Orientado a Objetos |







