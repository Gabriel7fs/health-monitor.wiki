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

Coming soon

