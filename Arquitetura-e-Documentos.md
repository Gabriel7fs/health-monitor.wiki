# Modelo C4
O modelo C4 é uma abordagem estruturada para descrever a arquitetura de software em diferentes níveis de detalhe.  

* **Contexto:** No nível de Contexto, o modelo descreve a visão geral 
do sistema e sua interação com os usuários e outros sistemas.

![ContextoNovo](https://github.com/user-attachments/assets/8aa9843d-74a2-4670-b395-17804c62b995)

* **Container:** O nível de Contêiner detalha os principais 
componentes de software que compõem o sistema e como eles 
interagem.

![ContainerNovo](https://github.com/user-attachments/assets/455c79d4-2168-4a79-9414-33f1e545011e)

* **Componente:** No nível de Componente, o modelo detalha a 
estrutura interna de cada contêiner.

![ComponenteNovo](https://github.com/user-attachments/assets/aa71bc58-3e0d-4ee0-a4a3-fdec4134e570)

# Modelo DER (Diagrama de Entidade-Relacionamento)

O Diagrama de Entidade-Relacionamento (DER) é uma representação gráfica que ilustra como as entidades em um sistema interagem entre si. Ele é amplamente utilizado no design de bancos de dados, pois oferece uma maneira clara e organizada de descrever a estrutura de um sistema, mostrando as entidades envolvidas, seus atributos, e os relacionamentos entre essas entidades.

![DER](https://github.com/user-attachments/assets/c0ea6d78-dcd6-4e24-b65a-843591034648)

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

