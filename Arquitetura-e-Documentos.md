# Modelo C4
O modelo C4 é uma abordagem estruturada para descrever a arquitetura de software em diferentes níveis de detalhe.  

* **Contexto:** No nível de Contexto, o modelo descreve a visão geral 
do sistema e sua interação com os usuários e outros sistemas.

![ContextoNovo](https://github.com/user-attachments/assets/8aa9843d-74a2-4670-b395-17804c62b995)

* **Container:** O nível de Contêiner detalha os principais 
componentes de software que compõem o sistema e como eles 
interagem.

![ContainerNovo](https://github.com/user-attachments/assets/455c79d4-2168-4a79-9414-33f1e545011e)

![ContainerIOT drawio](https://github.com/user-attachments/assets/a0c4c949-f10b-42cd-b6d8-b2bbe4362c84)

* **Componente:** No nível de Componente, o modelo detalha a 
estrutura interna de cada contêiner.

![ComponenteNovo](https://github.com/user-attachments/assets/aa71bc58-3e0d-4ee0-a4a3-fdec4134e570)

# Modelo DER (Diagrama de Entidade-Relacionamento)

O Diagrama de Entidade-Relacionamento (DER) é uma representação gráfica que ilustra como as entidades em um sistema interagem entre si. Ele é amplamente utilizado no design de bancos de dados, pois oferece uma maneira clara e organizada de descrever a estrutura de um sistema, mostrando as entidades envolvidas, seus atributos, e os relacionamentos entre essas entidades.

![DER](https://github.com/user-attachments/assets/d3c866ec-1014-45c7-9bfb-0966c4a47c4f)

**1. Entidade Paciente**

**Atributos:**

* **CPF (PK):** Chave primária que identifica unicamente cada paciente.<br>
* **Nome:** Nome completo do paciente.<br>
* **Data de nascimento:** Data de nascimento do paciente.<br>
* **Contato de emergência:** Contato que será notificado em casos de emergência.<br>
* **Senha:** Senha utilizada para autenticação no sistema.<br>
* **Descrição:** Representa a pessoa que está sendo monitorada pelo sistema. Esta entidade armazena as informações pessoais e de login do paciente.

**2. Entidade Monitor**

**Atributos:**

* **CPF (PK):** Chave primária que identifica unicamente cada monitor.<br>
* **Nome:** Nome completo do monitor.<br>
* **Senha:** Senha utilizada para autenticação no sistema.<br>
* **CPF Paciente (FK):** Chave estrangeira que associa o monitor a um paciente específico.<br>
* **Descrição:** Representa o usuário que é responsável por monitorar os pacientes no sistema. O monitor pode visualizar e acompanhar os dados dos pacientes.

**3. Entidade Sensor**

**Atributos:**

* **SensorID (PK):** Chave primária que identifica unicamente cada sensor.<br>
* **Frequência Cardíaca:** Valor da frequência cardíaca capturada pelo sensor.<br>
* **Oxigênio no Sangue:** Nível de oxigênio no sangue capturado pelo sensor.<br>
* **CPF Paciente (FK):** Chave estrangeira que associa o sensor ao paciente específico.<br>
* **Descrição:** Representa o dispositivo usado para monitorar os sinais vitais do paciente, como a frequência cardíaca e o nível de oxigênio no sangue.

**4. Tabela Associativa Monitor/Paciente**

**Atributos:**

* **MonitorCPF (FK):** Chave estrangeira que associa um monitor a um paciente.
* **PacienteCPF (FK):** Chave estrangeira que associa um paciente a um monitor.
* **Descrição:** Esta tabela associativa é necessária para modelar o relacionamento N
(muitos-para-muitos) entre monitores e pacientes. Isso significa que um paciente pode ser monitorado por vários monitores e vice-versa.

**5. Relacionamento "Possui"**

* **Descrição:** Representa o relacionamento entre Paciente e Sensor. Um paciente pode possuir um ou mais sensores, e cada sensor está associado a um único paciente. No diagrama, isso é indicado pelo losango "Possui", que conecta Paciente e Sensor.

# Casos de Uso

![Diagrama caso de uso](https://github.com/user-attachments/assets/f566a119-7c91-4e6c-8ae1-30f4aebadff7)

**Atores**:
- **Monitor**: Usuário responsável por visualizar os dados de batimentos e saturação e receber alertas em caso de irregularidades.
- **Paciente**: Usuário que utiliza o sensor para coletar dados de frequência cardíaca e SpO2.
- **Sistema**: Responsável por autenticar, validar contas, processar e exibir os dados.
- **Dispositivo IoT**: Sensor que coleta os dados de batimentos cardíacos e saturação do sangue.

**Principais Casos de Uso**:

1. **Registrar-se e Validar Conta**:
   - O monitor ou paciente realiza o registro, e o sistema inclui a validação da conta para garantir a autenticidade das informações.

2. **Fazer Login e Autenticar**:
   - Após o registro, o usuário pode fazer login. A autenticação é necessária para verificar as credenciais do usuário.

3. **Acessar Monitor e Visualizar Dados**:
   - O monitor pode acessar o sistema para visualizar os batimentos cardíacos e a saturação de um paciente.

4. **Posicionar o Sensor e Coletar Dados**:
   - O paciente posiciona o sensor para que o dispositivo IoT colete os dados de frequência cardíaca e SpO2.

5. **Tratar e Enviar Dados**:
   - O sistema processa os dados coletados para exibir os valores e identificar possíveis irregularidades. Caso detecte uma anomalia, uma notificação é enviada.

6. **Detectar Irregularidades e Notificar**:
   - Em caso de irregularidade nos dados, o sistema estende o caso de uso para enviar uma notificação de alerta via WhatsApp ao monitor responsável.

Esse diagrama de casos de uso detalha claramente as funcionalidades principais e suas interações, alinhando-se com o propósito do sistema de monitoramento contínuo e notificação de emergência em casos críticos.
