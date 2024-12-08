# Casos de Uso - BiomedbackTDD

## UC01 - Gerenciar Dependentes
**Descrição:** Permitir que responsáveis cadastrem e gerenciem informações dos dependentes.

- **Ator Principal:** Responsável.
- **Fluxo Principal:**
  1. O responsável acessa o sistema autenticado.
  2. Solicita o cadastro de um dependente informando nome, idade e contatos.
  3. O sistema valida as informações e registra o dependente.
  4. Retorna uma confirmação de sucesso.
- **Fluxo Alternativo:**
  - Caso as informações estejam inválidas, o sistema informa o erro e solicita correções.
- **Pré-condição:** O responsável deve estar autenticado.
- **Pós-condição:** O dependente é registrado no sistema e pode ser associado a um dispositivo.

---

## UC02 - Consultar Histórico de Escaneamento
**Descrição:** Permitir que responsáveis visualizem o histórico de escaneamentos dos dependentes.

- **Ator Principal:** Responsável.
- **Fluxo Principal:**
  1. O responsável seleciona um dependente.
  2. O sistema exibe o histórico de escaneamentos associados ao dependente.
- **Pré-condição:** O dependente deve estar cadastrado.
- **Pós-condição:** O histórico de escaneamentos é exibido.

---

## UC03 - Gerenciar Dispositivos
**Descrição:** Registrar dispositivos associados a responsáveis e seus dependentes.

- **Ator Principal:** Responsável.
- **Fluxo Principal:**
  1. O responsável registra um dispositivo no sistema.
  2. O sistema valida as informações e associa o dispositivo ao responsável.
  3. Retorna uma confirmação de sucesso.
- **Pré-condição:** O responsável deve estar autenticado.
- **Pós-condição:** O dispositivo é registrado e pode ser utilizado.

---

## UC04 - Enviar Notificações
**Descrição:** Permitir o envio de notificações push para responsáveis.

- **Ator Principal:** Sistema.
- **Fluxo Principal:**
  1. O sistema dispara uma notificação push para o responsável.
  2. O responsável recebe a notificação em seu dispositivo.
- **Pré-condição:** O dispositivo deve estar registrado e ativo.
- **Pós-condição:** A notificação é enviada e registrada no histórico.

---

## UC05 - Enviar Mensagens
### UC05.1 - Enviar E-mail
**Descrição:** Enviar e-mails de confirmação e recuperação de senha.

- **Ator Principal:** Sistema.
- **Fluxo Principal:**
  1. O usuário solicita a recuperação de senha.
  2. O sistema envia um e-mail com instruções de recuperação.
- **Pré-condição:** O e-mail do usuário deve estar registrado.
- **Pós-condição:** O e-mail é enviado com sucesso.

### UC05.2 - Enviar SMS
**Descrição:** Enviar SMS para notificações importantes.

- **Ator Principal:** Sistema.
- **Fluxo Principal:**
  1. O sistema envia um SMS para o número registrado do responsável.
  2. O responsável recebe a mensagem.
- **Pré-condição:** O número de telefone do responsável deve estar registrado.
- **Pós-condição:** O SMS é enviado com sucesso.

---

## UC06 - Gerenciar Segurança
**Descrição:** Proteger as operações por meio de autenticação e autorização.

- **Ator Principal:** Sistema.
- **Fluxo Principal:**
  1. O responsável realiza login com credenciais válidas.
  2. O sistema autentica o usuário utilizando JWT.
  3. O responsável acessa as funcionalidades autorizadas.
- **Pré-condição:** O usuário deve possuir credenciais válidas.
- **Pós-condição:** O usuário é autenticado e autorizado a acessar o sistema.

---

## UC07 - Consultar Documentação de API
**Descrição:** Permitir que desenvolvedores visualizem a documentação da API via Swagger.

- **Ator Principal:** Desenvolvedor.
- **Fluxo Principal:**
  1. O desenvolvedor acessa a URL do Swagger.
  2. O sistema exibe a documentação atualizada da API.
- **Pré-condição:** O Swagger deve estar configurado corretamente.
- **Pós-condição:** A documentação da API é exibida.

---

## UC08 - Codificar Dados Sensíveis
**Descrição:** Garantir que dados sensíveis sejam protegidos por codificação.

- **Ator Principal:** Sistema.
- **Fluxo Principal:**
  1. O sistema recebe dados sensíveis de um dependente ou responsável.
  2. Os dados são codificados utilizando o serviço de codificação.
- **Pré-condição:** O sistema deve possuir suporte à codificação.
- **Pós-condição:** Os dados são codificados com sucesso.

---

## UC09 - Registrar Logs de Operações
**Descrição:** Registrar logs para rastreamento de operações no sistema.

- **Ator Principal:** Sistema.
- **Fluxo Principal:**
  1. Uma operação crítica é executada (ex.: autenticação ou envio de notificação).
  2. O sistema registra um log da operação.
- **Pré-condição:** O sistema deve estar configurado para rastreamento.
- **Pós-condição:** O log é armazenado para auditoria.

