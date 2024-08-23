# Health Monitor - Solução para o Monitoramento Cardíaco

## Visão Geral

O **Health Monitor** é uma solução projetada para oferecer suporte essencial a pacientes com condições cardiovasculares e aos profissionais de saúde. Através de um dispositivo IoT portátil e um aplicativo móvel, o Health Monitor permite a coleta, análise e visualização de dados, garantindo que irregularidades sejam detectadas, possibilitando intervenções rápidas e eficazes.

## Identificação do Problema que Será Abordado

Doenças cardiovasculares são uma das principais causas globais de morbidade e mortalidade. Detectar e monitorar essas condições é crucial para prevenir complicações graves. Muitas vezes, as condições cardíacas não são detectadas a tempo, especialmente quando os pacientes não estão sob constante supervisão médica. O diagnóstico e acompanhamento de problemas cardiovasculares geralmente requer visitas periódicas ao médico e exames em ambientes controlados, o que pode resultar na falta de detecção de condições críticas entre consultas. O Health Monitor aborda diretamente essa lacuna ao fornecer uma ferramenta que permite o acompanhamento dos sinais vitais fora de ambiente hospitalar, oferecendo uma camada extra de segurança para aqueles que precisam de monitoramento regular.

## Relevância e Importância do Problema

O Health Monitor não só contribui para a qualidade de vida dos pacientes ao permitir que eles monitorem seus sinais vitais a qualquer momento, mas também oferece aos profissionais de saúde dados valiosos para tomar decisões informadas. Em um mundo onde a telemedicina e o acompanhamento remoto estão se tornando cada vez mais importantes, o Health Monitor se destaca como uma solução essencial e acessível.

## Proposta de Solução para o Problema Identificado

O Health Monitor oferece uma solução para o monitoramento cardíaco, com funcionalidades que incluem:

- **Monitoramento de Sinais Vitais:** Medição constante da frequência cardíaca e dos níveis de oxigênio no sangue, garantindo que os usuários tenham acesso a informações atualizadas sobre sua saúde.
- **Detecção e Notificação de Anomalias:** O sistema é projetado para identificar batimentos cardíacos anormais e enviar alertas imediatos tanto para o usuário quanto para os contatos de emergência cadastrados, permitindo uma resposta rápida a qualquer situação crítica.
- **Acompanhamento Remoto:** Médicos e familiares podem monitorar os sinais vitais do paciente à distância, permitindo intervenções conforme necessário e oferecendo tranquilidade aos cuidadores.
- **Aplicativo Móvel Intuitivo:** A integração com um aplicativo móvel facilita o acesso aos dados e configurações.
- **Conformidade com Padrões de Segurança:** O Health Monitor é desenvolvido em conformidade com as regulamentações de saúde, garantindo que todos os dados sejam tratados com segurança e privacidade.

## Gestão de Configuração

- **Controle de Versão:** Utilizaremos Git para o controle de versão, garantindo que todas as mudanças no código sejam rastreadas e gerenciadas eficientemente.
- **Fluxo de Trabalho:** O desenvolvimento será orientado a features, com cada nova funcionalidade sendo desenvolvida em uma branch específica, que será mergeada com a branch principal após homologação e aprovação.
- **Gestão de Demandas:** A gestão de tarefas será feita via Jira, onde cada nova demanda será acompanhada desde a sua criação até a implementação final.
- **Publicação:** As releases estáveis serão publicadas através de pipelines de CI/CD automatizadas, garantindo um processo de deploy eficiente e seguro na AWS.
