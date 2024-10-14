# Organização do Projeto

O projeto de **Monitoramento de Batimentos Cardíacos** foi estruturado seguindo a metodologia **Feature Driven Development** e gerenciado de forma incremental utilizando **Scrum**. As entregas foram definidas com base nas funcionalidades críticas do sistema, como a coleta de dados de pulso, conectividade IoT e notificações de emergência, todas gerenciadas através de um quadro **Scrum** no Jira.

O desenvolvimento seguiu o fluxo de trabalho **GitFlow**, o que garantiu uma organização eficiente e controle de versões ao longo do ciclo de desenvolvimento. O **GitFlow** divide o trabalho em diferentes *branches* para facilitar a gestão de funcionalidades, correções e lançamentos de versões. As principais *branches* usadas foram:

- **master/main**: Onde as versões estáveis e prontas para produção foram integradas.
- **develop**: Onde o desenvolvimento contínuo aconteceu, integrando novas *features* à medida que eram concluídas e testadas.
- **feature/xxx**: Branches específicas para cada nova *feature* (como a coleta de dados de pulso, alarmes e notificações de emergência), permitindo que o trabalho em funcionalidades individuais fosse realizado de forma isolada.
- **release/xxx**: Usada para preparar versões do sistema antes da liberação final.
- **hotfix/xxx**: Branches para correções rápidas de bugs ou ajustes críticos que precisavam ser aplicados diretamente na produção.

## Quadro Scrum

O quadro Scrum foi organizado nas seguintes colunas:

![image](https://github.com/user-attachments/assets/a6b74ad4-5f25-4834-ad04-b972f1e5ad17)

**TO DO:** Nesta coluna são listadas as features e tarefas que ainda não foram iniciadas. Elas são organizadas e priorizadas com base nas necessidades do projeto e nas user stories definidas.

**EM DESENVOLVIMENTO:** Aqui ficam as tarefas que estão atualmente sendo desenvolvidas pelo desenvolvedor.

**TESTE:** Após a conclusão do desenvolvimento de uma tarefa, ela é movida para esta coluna. Neste estágio, as funcionalidades estão passando por uma fase de testes.

**CONCLUÍDO:** Essa coluna é reservada para tarefas que já foram finalizadas, testadas e validadas. A tarefa nesta coluna já foi integrada ao código base da branch main ou develop, dependendo da estratégia de release, e está pronta para ser usada ou liberada em produção.

---

A adoção do **GitFlow** em conjunto com a metodologia **Scrum** garantiu um desenvolvimento bem controlado e integrado, permitindo que novas funcionalidades fossem incorporadas de forma contínua e controlada, com alta visibilidade do progresso e controle de qualidade.
