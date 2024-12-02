# Modelagem C4 da Aplicação ZloHub

A modelagem C4 é uma abordagem para descrever a arquitetura de software, utilizando quatro níveis de abstração: Contexto, Contêineres, Componentes e Código. Essa técnica ajuda a criar uma visão clara e compreensível do sistema, desde o panorama geral até os detalhes mais técnicos, garantindo alinhamento entre equipes técnicas e não técnicas.

---

## Diagrama de Contexto

### O que é?
O diagrama de contexto fornece uma visão geral da aplicação, mostrando como ela interage com atores externos, como usuários e sistemas. Ele é útil para:
- Identificar quem usa o sistema.
- Mapear os sistemas externos com os quais o sistema se comunica.
- Entender os fluxos de dados em alto nível.

### O que este diagrama agrega à aplicação?
- Demonstra como o frontend do **ZloHub** interage com usuários (Cuidadores e Responsáveis), o microserviço de autenticação **ZloLogin** e o backend do **HubZlo**.
- Mostra as dependências externas, como o sistema de gerenciamento de responsáveis.

**Diagrama de Contexto:**
![image](https://github.com/user-attachments/assets/24d48f11-ada7-41da-a920-c5d452b6256f)

---

## Diagrama de Contêineres

### O que é?
O diagrama de contêineres detalha os principais contêineres do sistema, como aplicativos, serviços e bancos de dados, além de suas interações. Ele é útil para:
- Entender como o sistema está dividido em contêineres.
- Identificar protocolos de comunicação entre os contêineres.
- Mapear onde os dados estão armazenados.

### O que este diagrama agrega à aplicação?
- Explica como o frontend, backend e microserviços interagem para suportar as funcionalidades da aplicação.
- Destaca a comunicação com o banco de dados PostgreSQL e o sistema externo de gerenciamento.

**Diagrama de Contêineres:**
![Diagrama em branco (6)](https://github.com/user-attachments/assets/567b6e7b-024b-4b1e-a762-fdb1ed46bdde)

---

## Diagrama de Componentes

### O que é?
O diagrama de componentes detalha a arquitetura interna de um contêiner específico, mostrando os principais componentes de software e suas interações. Ele é útil para:
- Visualizar a divisão de responsabilidades dentro de um contêiner.
- Mapear dependências entre componentes.
- Facilitar a compreensão técnica para desenvolvedores.

### O que este diagrama agrega à aplicação?
- Mostra como o **HubZlo Backend** está dividido em componentes como serviços REST, repositórios e camadas de negócio.
- Ajuda a identificar pontos de interação, como o uso de serviços de autenticação pelo backend.

**Diagrama de Componentes:**
![image](https://github.com/user-attachments/assets/5d4a3bf8-f534-4027-b7a6-35d578afbb91)

---

## Diagrama de Código

### O que é?
O diagrama de código foca em um nível altamente detalhado, mostrando classes, métodos ou pacotes. Ele é opcional na modelagem C4 e útil principalmente para desenvolvedores.

### O que este diagrama agrega à aplicação?
- Detalha a organização interna de um componente, como o gerenciamento de candidaturas no backend.
- Permite um entendimento aprofundado da estrutura do código.

**Diagramas de Código:**

1. Diagramas do backend ZloHub:

![image](https://github.com/user-attachments/assets/cc1b1877-d6c1-4847-a71f-f0f1c3f88fe0)

![image](https://github.com/user-attachments/assets/331ab2cf-998f-4bb4-ad1a-d829a7fc7231)

![image](https://github.com/user-attachments/assets/cc6a29e8-179b-452a-918e-4eaba39b5920)

Diagramas com métodos:

![image](https://github.com/user-attachments/assets/8cca9f17-63bb-40eb-81b5-5028817ba780)

![image](https://github.com/user-attachments/assets/85fb346b-a837-4f73-a9d9-b8dccf937bfb)

![image](https://github.com/user-attachments/assets/3c689414-9e99-417e-b090-4af96bec223f)

2. Diagramas do backend ZloLogin:

![image](https://github.com/user-attachments/assets/f41a8042-a18e-4a1a-976a-cec0ece2e50d)

![image](https://github.com/user-attachments/assets/d0b1ebb2-e13f-40fb-9ad3-b424455a6cfc)

Diagramas com métodos:

![image](https://github.com/user-attachments/assets/eef14e23-d94d-4bc5-8761-21b5a8551d74)

![image](https://github.com/user-attachments/assets/c7725049-f387-4b06-aae5-ee94d95853ba)