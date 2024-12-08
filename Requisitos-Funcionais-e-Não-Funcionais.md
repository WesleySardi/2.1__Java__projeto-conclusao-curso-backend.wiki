# Requisitos do Sistema - BiomedbackTDD

## Requisitos Funcionais

### Configuração
- **RF01:** O sistema deve integrar o Swagger para documentação automatizada de APIs.
- **RF02:** Permitir configuração de segurança por meio de JWT.

### Controle de Dependentes
- **RF03:** Deve ser possível cadastrar, atualizar, consultar e excluir dependentes.
- **RF04:** Registrar histórico de escaneamento relacionado aos dependentes.

### Gerenciamento de Armazenamento de Dispositivos
- **RF05:** Permitir o registro e a consulta de dispositivos associados a responsáveis.

### Notificações
- **RF06:** Enviar notificações push para dispositivos móveis.
- **RF07:** Registrar e gerenciar o histórico de notificações enviadas.

### Envio de Mensagens
- **RF08:** Enviar e-mails de confirmação e recuperação de senha.
- **RF09:** Enviar SMS para alertas e notificações importantes.

### Codificação e Decodificação
- **RF10:** Realizar a codificação segura de dados sensíveis.
- **RF11:** Decodificar dados quando necessário para exibição ou processamento.

### Segurança
- **RF12:** Implementar autenticação e autorização baseada em JWT.
- **RF13:** Garantir que todas as operações sejam protegidas contra acesso não autorizado.

### Repositórios e Mapeamento
- **RF14:** Utilizar interfaces para manipulação de entidades no banco de dados.
- **RF15:** Implementar mapeamento de dados entre entidades e DTOs.

### Serviços
- **RF16:** Gerenciar regras de negócio por meio de serviços específicos para cada entidade.
- **RF17:** Garantir que cada operação seja realizada com validações consistentes.

### Utilitários
- **RF18:** Disponibilizar ferramentas para manipulação de dados auxiliares, como geradores de código para SMS.

---

## Requisitos Não Funcionais

### Escalabilidade
- **RNF01:** O sistema deve suportar múltiplos usuários simultâneos sem degradação significativa de performance.
- **RNF02:** O backend deve ser escalável horizontalmente em ambientes de produção.

### Segurança
- **RNF03:** Todas as APIs devem ser protegidas por SSL/TLS.
- **RNF04:** Dados sensíveis devem ser armazenados de forma criptografada no banco de dados.

### Confiabilidade
- **RNF05:** O sistema deve garantir alta disponibilidade com no mínimo 99,9% de uptime mensal.
- **RNF06:** Todas as operações críticas devem ter suporte a logs e rastreamento.

### Usabilidade
- **RNF07:** As APIs devem seguir boas práticas de REST, facilitando a integração com clientes.
- **RNF08:** A documentação do Swagger deve ser clara e acessível.

### Desempenho
- **RNF09:** Responder às solicitações REST em menos de 300ms para operações comuns.
- **RNF10:** Garantir que o envio de notificações (push, SMS e e-mail) seja concluído em até 5 segundos.

### Manutenibilidade
- **RNF11:** O código deve seguir padrões de clean code e arquitetura modular.
- **RNF12:** O sistema deve ter cobertura de testes unitários mínima de 80%.

### Compatibilidade
- **RNF13:** O sistema deve ser compatível com bancos de dados PostgreSQL 14 ou superiores.
- **RNF14:** Garantir suporte a APIs compatíveis com dispositivos Android e iOS.

---

## Estrutura de Diretórios
- A estrutura do backend foi organizada para separar as responsabilidades por domínio e funcionalidade:
  - **Config:** Configurações do sistema, como Swagger e segurança.
  - **Controllers:** Lida com as requisições e respostas.
  - **DTOs:** Definições de objetos de transferência de dados.
  - **Entities:** Entidades representando os modelos de dados do sistema.
  - **Repositories:** Interfaces para acesso ao banco de dados.
  - **Services:** Contém lógica de negócios específica para cada funcionalidade.
  - **Util:** Utilitários gerais para suporte ao sistema.
  - **VO:** Objetos de valor para manipulação de dados específicos.

