# Modelo C4
O modelo C4 é uma abordagem estruturada para descrever a arquitetura de software em diferentes níveis de detalhe.  

* **Contexto:** No nível de Contexto, o modelo descreve a visão geral 
do sistema e sua interação com os usuários e outros sistemas.

![Contexto_C4](https://github.com/user-attachments/assets/29abea7e-5757-487c-adbc-4b3a026f9a35)

* **Container:** O nível de Contêiner detalha os principais 
componentes de software que compõem o sistema e como eles 
interagem.

![Container_C4](https://github.com/user-attachments/assets/3805330e-19d2-482d-bca6-872c7808bb80)

![ContainerIOT drawio](https://github.com/user-attachments/assets/a0c4c949-f10b-42cd-b6d8-b2bbe4362c84)

# Modelo DER (Diagrama de Entidade-Relacionamento)

O Diagrama de Entidade-Relacionamento (DER) é uma representação gráfica que ilustra como as entidades em um sistema interagem entre si. Ele é amplamente utilizado no design de bancos de dados, pois oferece uma maneira clara e organizada de descrever a estrutura de um sistema, mostrando as entidades envolvidas, seus atributos, e os relacionamentos entre essas entidades.

![DER](https://github.com/user-attachments/assets/f1c7f200-31d3-468e-807b-d4ca3030784c)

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

![NovoUseCase drawio](https://github.com/user-attachments/assets/d7364c06-0560-4963-8be6-306c0fec2f64)

### **Atores:**

1. **Monitor:**
   - Usuário responsável por visualizar dados coletados, analisar informações e receber alertas de irregularidades.

2. **Paciente:**
   - Usuário que utiliza o dispositivo IoT para realizar a coleta dos dados de saúde (frequência cardíaca e saturação de oxigênio).

3. **Sistema:**
   - Módulo central da aplicação responsável por validar, autenticar, processar e exibir os dados dos usuários. Também é responsável por detectar irregularidades e enviar alertas.

4. **Dispositivo IoT:**
   - Sensor utilizado para coletar dados biométricos (frequência cardíaca e SpO2) e transmiti-los para o sistema.

### **Casos de Uso e Descrições:**

#### 1. **Realizar cadastro e Validar Conta (`<<include>>`)**
   - **Descrição:** Permite que monitores e pacientes criem suas contas no sistema. A validação da conta é um passo obrigatório para garantir a autenticidade e segurança das informações.

#### 2. **Realizar login e Autenticar (`<<include>>`)**
   - **Descrição:** Após o registro, os usuários podem acessar suas contas por meio do login. A autenticação é obrigatória para validar credenciais.

#### 3. **Acessar Monitor, Visualizar bpm e SpO2 (`<<extend>>`)**
   - **Descrição:** Monitores podem acessar o sistema para visualizar os dados biométricos dos pacientes, permitindo acompanhamento remoto.

#### 4. **Visualizar bpm e SpO2, Analisar e exibir dados (`<<include>>`)**
   - **Descrição:** Após o sistema tratar ele irá exibir os dados permitindo que os usuário possam estar visualizando.

#### 5. **Analisar e exibir dados, Coletar e enviar bpm e SpO2 (`<<include>>`)**
   - **Descrição:** Os dados capturados pelo sensor são enviados ao sistema para análise, exibição e armazenamento.

#### 6. **Posicionar Sensor, Coletar e enviar bpm e SpO2 (`<<include>>`)**
   - **Descrição:** Os pacientes posicionam o dispositivo IoT corretamente para iniciar a coleta de dados, essencial para o funcionamento do sistema.

#### 7. **Analisar e exibir dados, Identificar bpm ou Spo2 irregular e Alertar Monitor e Paciente (`<<extend>>`, `<<include>>`)**
   - **Descrição:** O sistema verifica os dados processados em busca de irregularidades. Caso sejam detectadas anomalias, o sistema inclui sua funcionalidade para disparar um alerta tanto para o paciente quanto para o monitor.

### **Relacionamentos Identificados:**

- **`<<include>>`:** Indica que o caso de uso inclui obrigatoriamente outro caso. Exemplos:
  - Registrar-se inclui Validar Conta.
  - Fazer Login inclui Autenticar.

- **`<<extend>>`:** Indica uma funcionalidade opcional ou condicional que é realizada em um cenário específico. Exemplo:
  - Analisar e exibir dados estende Identificar bpm ou Spo2 irregular, pois pode ou não ser identificado irregularidades na FC ou SpO2 do usuário paciente.

