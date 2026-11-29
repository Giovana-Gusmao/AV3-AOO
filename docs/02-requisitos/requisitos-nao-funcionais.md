# Requisitos não funcionais

| Código | Requisito não funcional | Descrição |
|---|---|---|
| RNF-001 | Autenticação segura | O sistema deverá exigir autenticação por credenciais individuais para acesso às funcionalidades protegidas. |
| RNF-002 | Proteção de senhas | As senhas dos usuários não deverão ser armazenadas nem disponibilizadas em texto puro, devendo ser protegidas por mecanismo seguro de armazenamento. |
| RNF-003 | Controle de autorização | O sistema deverá restringir o acesso às funcionalidades e informações de acordo com os perfis e permissões atribuídos a cada usuário. |
| RNF-004 | Proteção das informações profissionais | O sistema deverá impedir que usuários sem autorização, incluindo recepcionistas, acessem o conteúdo profissional detalhado dos registros de atendimento. |
| RNF-005 | Rastreabilidade | O sistema deverá manter registros das operações relevantes, permitindo identificar o usuário responsável, a ação realizada e o momento da operação. |
| RNF-006 | Desempenho | As operações rotineiras, como consulta de agenda, pacientes, unidades e disponibilidade, deverão apresentar resposta em até 3 segundos, em condições normais de utilização. |
| RNF-007 | Facilidade de uso | A interface deverá permitir que uma recepcionista treinada realize o fluxo de agendamento, da seleção do paciente até a confirmação da reserva, em no máximo 6 interações principais, sem necessidade de ferramenta externa. |
| RNF-008 | Feedback ao usuário | Toda operação rejeitada por validação deverá apresentar mensagem clara e compreensível, informando o motivo da recusa e, quando aplicável, orientando a correção sem expor informações sigilosas. |
| RNF-009 | Flexibilidade | O sistema deverá permitir cadastrar novas unidades e áreas de atuação por meio das funcionalidades administrativas, sem necessidade de alteração de código-fonte ou da estrutura de banco de dados para esses cadastros. |
| RNF-010 | Consistência dos dados | O sistema deverá preservar a consistência entre vínculos profissionais, disponibilidades, pacientes, agendamentos e atendimentos, evitando informações contraditórias. |
| RNF-011 | Idempotência de operações críticas | Operações críticas de criação ou alteração deverão evitar efeitos duplicados quando uma mesma solicitação for enviada repetidamente de forma acidental, especialmente em processos como criação de agendamentos. |
| RNF-012 | Integridade da agenda | Após a conclusão válida de um agendamento, o horário correspondente não deverá continuar disponível para outro agendamento conflitante. |
| RNF-013 | Disponibilidade do sistema | A plataforma deverá apresentar disponibilidade mensal mínima de 99%, desconsiderando períodos de manutenção planejada e previamente comunicada. A apuração deverá considerar o tempo acessível em relação ao tempo previsto de operação no mês. |
| RNF-014 | Responsividade | A interface deverá ser responsiva e permitir utilização adequada em computadores, tablets e navegadores de dispositivos móveis, sem necessidade de desenvolvimento de aplicativo móvel específico. |
| RNF-015 | Manutenibilidade | A solução deverá ser estruturada com responsabilidades bem definidas, interfaces explícitas, baixo acoplamento e ausência de dependências circulares entre seus principais componentes, favorecendo futuras correções e evoluções. |
