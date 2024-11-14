# Ambiente

## Requisitos necessários

1. **Java Development Kit (JDK)**:
   - **Versão utilizada no projeto**: Versão: JDK 17 ou superior.
   - **Instalação**: [Instruções para instalar o JDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).

2. **Node.js e npm**:
   - **Versão utilizada no projeto**: Node.js v20.17.0.
   - **Instalação**: [Instruções para instalar o Node.js](https://nodejs.org/en/).

3. **Ionic CLI**:
   - **Versão utilizada no projeto**: Ionic 8.0.0.
   - **Instalação**: Para instalar o Ionic execute esse comando no terminal:
     ```bash
     npm install -g @ionic/cli
     ```

4. **Docker (opcional)**:
   - **Versão utilizada no projeto**: Docker CE (Community Edition) 27.2.0.
   - **Instalação**: [Instruções para instalar o Docker](https://docs.docker.com/get-docker/).

## Passos para Subir a Aplicação

### 1. Clone o Repositório

- No Windows use o Prompt de Comando ou o PowerShell, caso for macOS ou Linux, pode usar o terminal padrão e execute o comando:
  ```bash
  git clone https://github.com/usuario/repositorio.git
  ```
- Navegue para o diretório clonado:
  ```bash
  cd repositorio-clonado
  ```

### 2. Configuração Backend (Java Spring)

- Utilize o comando cd para navegar até a pasta do backend:
  ```bash
  cd backend
  ```
- Agora que está no diretório correto, execute os seguintes comandos para compilar e executar o projeto com Maven:
  ```bash
  mvn clean install
  mvn spring-boot:run
  ```
- Verifique se o backend está rodando em: http://localhost:8080.

### 3. Configuração Frontend (Ionic com Angular)

- Utilize o comando cd para navegar até a pasta do frontend:
  ```bash
  cd frontend
  ```
- Agora que está no diretório correto, execute o seguinte comando para compilar e executar o projeto:
  ```bash
  npm install
  ```

  ```bash
  ionic serve
  ```
- Verifique se o frontend está rodando em: http://localhost:4200/.

## Gerando um APK para Android

Para gerar um APK (Android Package) da sua aplicação Ionic, siga os passos abaixo:

### 1. Instalar o Android e SDK

- Para instalar o Android Studio acesse o link: [Instalar o Android Studio](https://developer.android.com/studio?hl=pt-br&_gl=1*1h353x8*_up*MQ..&gclid=EAIaIQobChMIkIbqtZatiAMVb2FIAB212hdlEAAYASAAEgKcrfD_BwE&gclsrc=aw.ds)

- Após instalar, abra o **Android Studio** e vá até **SDK Manager**:
  - Acesse **File** > **Settings** > **Appearance & Behavior** > **System Settings** > **Android SDK**.
  - Selecione e instale a última versão da **API Android** e as ferramentas necessárias.

### 2. Adicionar a plataforma Android ao projeto

- No terminal, dentro do diretório do frontend do projeto, adicione a plataforma Android:
  ```bash
  ionic capacitor add android
  ```

### 3. Abrir o projeto no Android Studio

- Após adicionar a plataforma Android, abra o projeto no Android Studio com o seguinte comando:
  ```bash
  ionic capacitor open android
  ```

- Isso irá abrir o Android Studio com a configuração do projeto.

### 4. Configurar as opções de build no Android Studio

- No **Android Studio**:
  - Verifique se o projeto está sincronizado com o **Gradle**.
  - Certifique-se de que a **configuração de build** está em **release** para gerar um APK otimizado.
  - Para ajustar configurações como nome do pacote, versão do app, ícone, etc., modifique o arquivo `AndroidManifest.xml` e outras configurações no Android Studio conforme necessário.

### 5. Gerar o APK

- No Android Studio, vá até **Build** > **Build Bundle(s)/APK(s)** > **Build APK(s)**.
  - O Android Studio começará a compilar o projeto e, ao final, fornecerá o caminho onde o APK foi gerado.
  
- O APK será gerado na pasta de saída de builds e você poderá encontrá-lo na mensagem que aparecerá no Android Studio ou no diretório `/android/app/build/outputs/apk/release/`.

### 6. Testar o APK

- Após gerar o APK, você pode testar o aplicativo em um dispositivo físico Android ou em um emulador, instalando diretamente o arquivo APK gerado.

## Montando Sensor

### Componentes Necessários para uso

Para o desenvolvimento do sensor serão necessário os seguintes componentes:

1. Placa Microcontrolador esp32
2. Protoboard de 400 pinos
3. Kit jumpers macho-macho
4. Sensor de Batimentos Cardíacos e Oxigenação MAX30100

### Sensor MAX30100 – Sensor de Batimento Cardíaco e Oxímetro

O sensor MAX30100 utiliza dois LEDs (um vermelho e um infravermelho) e um fotodetector para medir a frequência cardíaca e a saturação de oxigênio no sangue. Os LEDs iluminam uma parte do corpo, como o dedo ou lóbulo da orelha, e o fotodetector capta a luz refletida. Durante a pulsação, o volume de sangue oxigenado aumenta, absorvendo mais luz infravermelha e permitindo maior passagem da luz vermelha. Quando o coração relaxa, o volume de sangue diminui, alterando a absorção de luz. Com essas variações, o sensor determina a frequência cardíaca e o nível de oxigênio no sangue.

### Função dos Pinos

![Captura de tela 2024-11-13 012446](https://github.com/user-attachments/assets/ac8b12fd-4ed8-4266-8a8e-1e62af66a5c1)

**Vin:** Pino de alimentação com tensão entre 3,3V e 5V;

**SCL:** Serial clock para sincronização da comunicação;

**SDA:** Serial data para envio e recebimento de dados;

**INT:** Pino que pode ser programado para gerar interrupções de pulso. Está em nível lógico alto. Quando ocorre uma interrupção, o pino é colocado em nível lógico baixo até que a interrupção seja parada;

**IRD:** Pino para acionamento do LED infravermelho;

**RD:** Pino para acionamento do LED vermelho;

**GND:** Aterramento do sensor.

### Sobre o MAX30100

O sensor MAX30100 não funciona de forma ideal com o ESP32, devido às diferenças de nível lógico. O ESP32 utiliza níveis lógicos de 3,3V para suas portas digitais, enquanto o MAX30100 tem seus resistores pull-up conectados a um regulador de 1,8V. Isso cria um problema de comunicação, pois a tensão de 1,8V pode não ser reconhecida de forma confiável como um nível lógico alto pelo ESP32, que espera uma tensão próxima a 3,3V para interpretar como HIGH.

Uma alternativa para contornar esse problema é realizando a remoção dos resistores da placa como na imagem abaixo

![image](https://github.com/user-attachments/assets/e498ccab-2bd2-4a32-b057-02d850876cc5)

Após essa alteração, basta montar o o protótipo da seguinte forma:

![image](https://github.com/user-attachments/assets/08e18553-838e-498c-bd89-2956148a95e7)

- O pino Vin do sensor deve ser conectado à entrada 3.3V do Arduino.
- O pino SCL deve ser ligado à entrada SCL do Arduino.
- O pino SDA deve ser conectado à entrada SDA do Arduino.
- O pino INT deve ser conectado à porta digital 2 do Arduino.
- O pino GND do sensor deve ser conectado ao GND do Arduino.

### Configurando Arduino IDE para esp32 e baixando bibliotecas

Para usar o ESP32 e o sensor MAX30100 na Arduino IDE, é necessário configurar corretamente a IDE e baixar as bibliotecas necessárias. Siga os passos abaixo para preparar o ambiente de desenvolvimento:

### Configurando Arduino IDE para ESP32 e baixando bibliotecas

1. **Instalar a Arduino IDE**:
   - Baixe e instale a Arduino IDE a partir do [site oficial](https://www.arduino.cc/en/software).

2. **Adicionar a Placa ESP32 à IDE**:
   - Abra a Arduino IDE.
   - Vá em **Arquivo** > **Preferências**.
   - No campo **URLs Adicionais para Gerenciadores de Placas**, adicione a URL:
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```
   - Clique em **OK**.

![image](https://github.com/user-attachments/assets/b65a3b74-1b3a-40c7-9f86-a9776559e233)

3. **Instalar o Suporte para ESP32**:
   - Vá em **Ferramentas** > **Placa** > **Gerenciador de Placas**.
   - Pesquise por **ESP32** e clique em **Instalar**.

![image](https://github.com/user-attachments/assets/5474b19b-82a3-4899-bffc-c228a102d827)

4. **Instalar bibliotecas necessárias**:
   - Vá em **Sketch** > **Incluir Biblioteca** > **Gerenciar Bibliotecas**.
   - Pesquise por **MAX30100** e instale a biblioteca.
   - Certifique-se de ter a biblioteca **WiFi** e outras dependências instaladas.

![image](https://github.com/user-attachments/assets/b37c7533-dcae-43e0-a305-03484770f406)

Com essas etapas, a IDE Arduino estará configurada para programar o ESP32 e usar o sensor MAX30100.



