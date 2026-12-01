### Diagrama de Objetos — Cenário Fictício de Atendimento

**Objetivo do Artefato:**
Este diagrama tem como objetivo validar o Modelo de Classes (CLS-01) por meio de uma instância (um "print" do sistema em um momento específico). Ele mostra como os objetos se relacionam na prática durante a execução de um cenário de agendamento e atendimento, provando que as multiplicidades, associações e regras de negócio definidas na modelagem são viáveis e consistentes.

**Como Ler o Diagrama:**
* **Objetos (retângulos sublinhados):** Cada retângulo representa uma instância de uma classe. O formato é `nomeDoObjeto : NomeDaClasse` (ex: `paciente1 : Paciente`). 
* **Atributos com Valores:** Abaixo do nome do objeto, estão os atributos da classe preenchidos com valores fictícios. Exemplo: o objeto `psicologo1` tem `nome = Carlos Souza` e `ativo = true`.
* **Links (linhas):** As linhas conectam os objetos e representam as associações do modelo de classes. O texto sobre a linha indica o papel da associação (ex: `possui vínculo`, `realiza atendimento`, `contém`).
* **Dados Fictícios:** Todos os nomes, CPFs e IDs (UUIDs) são fictícios e gerados apenas para fins de ilustração acadêmica, garantindo a conformidade com a regra de não utilizar dados reais de pacientes (LGPD).

**Relação com o Sistema:**
* **Validação das Multiplicidades:** O diagrama comprova as regras de negócio de cardinalidade. Por exemplo, o objeto `paciente1` está ligado ao `psicologo1` através do objeto `vinculoPaciente1`, provando que o vínculo é uma entidade própria que conecta os dois. Além disso, o `agendamento1` aponta para uma `unidade1` e uma `disponibilidade1`, mostrando que um agendamento precisa de um local e um horário reservado.
* **Comprovação da Transação de Atendimento:** O cenário mostra que o `atendimento1` foi gerado a partir de um `agendamento1`. O objeto `versao1 : VersaoAtendimento` está ligado ao atendimento através de uma composição (losango preenchido), provando que a primeira versão do prontuário é criada e mantida (atendendo à RN-015).
* **Auditoria e Rastreabilidade:** Os dois objetos `auditoria1` e `auditoria2` mostram o registro passo a passo. O primeiro registra a criação do agendamento e do vínculo, e o segundo registra o atendimento e a atualização da situação para "Realizado". Isso comprova o RNF-005 na prática.
* **Estado do Objeto:** O atributo `situacao` do `agendamento1` está como `REALIZADO`, demonstrando que o ciclo de vida (EST-01) foi concluído com sucesso para este objeto específico.
