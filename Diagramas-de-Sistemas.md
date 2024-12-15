## Diagrama de arquitetura da aplicação:

![diagrama c4-Arquitetura Backend drawio](https://github.com/user-attachments/assets/89d3a968-f635-4e8e-908b-dc0aafce4ab9)

---

## **Resumo da Arquitetura**
- **Hospedagem**: AWS Elastic Beanstalk (gerenciado em EC2).  
- **Banco de Dados**: AWS RDS (PostgreSQL).  
- **Notificações**:  
   - **Push**: Google Cloud (Firebase).  
   - **SMS**: Twilio.  
   - **E-mail**: SendGrid.  
- **Segurança**: Proteção de credenciais do Firebase Cloud Messaging (FCM).  

---

# **Arquitetura do ZloTrackband Back-End**

A arquitetura do **ZloTrackband Back-End** foi projetada para garantir escalabilidade, segurança e integração eficiente com serviços externos. O sistema utiliza uma combinação de serviços gerenciados da **AWS Cloud** e **Google Cloud**, além de ferramentas externas para envio de notificações, SMS e e-mails.

---

## **Componentes Principais**

### 1. **AWS Cloud**
A aplicação é hospedada na infraestrutura da **AWS**, garantindo alta disponibilidade e desempenho:

- **Elastic Beanstalk Container**:  
   - Gerencia automaticamente o deployment e o balanceamento de carga da aplicação back-end.  
   - Contém a **instância do ZloMainApp** responsável por processar as requisições.

- **EC2 Instance Contents**:  
   - Executa a aplicação back-end dentro de uma instância EC2 configurada, oferecendo suporte ao processamento e tratamento das requisições.

- **AWS RDS (Banco de Dados ZloMainApp)**:  
   - Banco de dados relacional responsável por armazenar todas as informações dos usuários, dependentes, histórico de localizações, notificações e demais dados sensíveis.  
   - Utiliza **PostgreSQL** para armazenamento eficiente e seguro dos dados.  

- **Credenciais do Firebase SDK Admin**:  
   - Armazena as credenciais seguras necessárias para utilizar o serviço do **Firebase Admin SDK**, permitindo a comunicação com o serviço de push notifications do Google Cloud.  
   - Configuração protegida com **criptografia em repouso**.

---

### 2. **Google Cloud - Push Notification Service**
- Serviço utilizado para o envio de notificações push em tempo real para os dispositivos móveis associados ao sistema.  
- Gerenciado pelo **Firebase Cloud Messaging (FCM)**, responsável por entregar mensagens seguras e rápidas aos usuários.

---

### 3. **Serviços Externos**

- **Twilio (API de Envio de SMS)**:  
   - Utilizado para envio de notificações via SMS aos responsáveis cadastrados.  
   - Garante alta confiabilidade na entrega de mensagens críticas.

- **SendGrid (API de Envio de E-mail)**:  
   - Utilizado para envio de e-mails transacionais e notificações importantes.  
   - Facilita o envio de mensagens como confirmações de cadastro, alertas e informações de segurança.

---

## **Fluxo de Operação**

1. **Requisições Back-End**:
   - O **frontend** ou **dispositivos NFC** enviam requisições para a **instância ZloMainApp** gerenciada pelo **Elastic Beanstalk**.

2. **Acesso ao Banco de Dados**:
   - A aplicação consulta ou envia informações ao banco de dados relacional **AWS RDS** (PostgreSQL), garantindo persistência de dados.

3. **Envio de Notificações**:
   - Notificações **Push** são enviadas através do **Firebase Push Notification Service** no **Google Cloud**.  
   - Mensagens **SMS** são enviadas via **Twilio**.  
   - E-mails são enviados via **SendGrid**.

4. **Segurança e Escalabilidade**:
   - Todas as comunicações são protegidas com **HTTPS/TLS 1.3**.
   - Logs e registros críticos são gerenciados para rastreabilidade e auditoria.

---

Essa arquitetura garante uma integração eficiente entre serviços, alta disponibilidade e conformidade com as melhores práticas de desenvolvimento back-end. 
