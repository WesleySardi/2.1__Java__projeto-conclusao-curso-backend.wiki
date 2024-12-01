O back-end do sistema é estruturado de forma modular e organizado em camadas, permitindo fácil manutenção, escalabilidade e separação de responsabilidades.


### Diagrama do banco de dados

![image](https://github.com/user-attachments/assets/8f29875e-9115-453a-ae43-96697ecd0ee9)

### Resumo das principais entidades e seus propósitos.

---

## **Tabelas**

**1. `email_handler`**
- Armazena informações sobre e-mails enviados e recebidos.
- Principais campos:
  - `email_code` (PK): Código do e-mail.
  - `send_date`: Data de envio.
  - `return_date`: Data de retorno.
  - `email_user`: Usuário do e-mail.

---

**2. `enderecos_terceiro`**
- Contém informações de endereço dos terceiros.
- Principais campos:
  - `endereco_ter_id` (PK): Identificador do endereço.
  - `cep`, `rua`, `cidade`, `estado`, etc.: Detalhes do endereço.

---

**3. `historico_cirurgias`**
- Registra informações sobre cirurgias realizadas.
- Principais campos:
  - `id_cirurgia` (PK): Identificador da cirurgia.
  - `nome_cir`: Nome da cirurgia.
  - `data_cir`: Data da cirurgia.

---

**4. `historico_scan`**
- Armazena dados de escaneamentos realizados.
- Principais campos:
  - `id_scan` (PK): Identificador do escaneamento.
  - `coordenada_scan`: Localização do escaneamento.
  - `data_scan`: Data do escaneamento.

---

**5. `planos`**
- Gerencia informações de planos associados aos responsáveis.
- Principais campos:
  - `id_plano` (PK): Identificador do plano.
  - `nome_plano`: Nome do plano.
  - `valor_plano`: Valor do plano.

---

**6. `responsavel`**
- Contém informações sobre os responsáveis.
- Principais campos:
  - `cpf_res` (PK): CPF do responsável.
  - `nome_res`, `idade_res`, `email_res`: Dados pessoais.
  - `plano_assinado`: FK para `planos`.

---

**7. `terceiro`**
- Registra informações sobre terceiros que interagem no sistema.
- Principais campos:
  - `cpf_ter` (PK): CPF do terceiro.
  - `endereco_id_ter`: FK para `enderecos_terceiro`.

---

**8. `dispositivos`**
- Gerencia dispositivos cadastrados.
- Principais campos:
  - `id_dispositivo` (PK): Identificador do dispositivo.
  - `token_dispositivo`: Token único do dispositivo.
  - `cpf_responsavel`: FK para `responsavel`.

---

**9. `notificacoes`**
- Contém notificações enviadas aos responsáveis.
- Principais campos:
  - `id_notificacao` (PK): Identificador da notificação.
  - `titulo`, `mensagem`: Conteúdo da notificação.
  - `cpf_responsavel`: FK para `responsavel`.

---

**10. `pips`**
- Armazena informações de PIPs associados aos responsáveis.
- Principais campos:
  - `pip_tag_id` (PK): Identificador do PIP.
  - `cpf_res_pip`: FK para `responsavel`.

---

**11. `dependente`**
- Registra dados de dependentes.
- Principais campos:
  - `cpf_dep` (PK): CPF do dependente.
  - `cpf_res_dep`: FK para `responsavel`.
  - `id_cirurgia_dep`: FK para `historico_cirurgias`.
  - `id_scan_dep`: FK para `historico_scan`.

---

**12. `scanhistory`**
- Armazena históricos de escaneamentos realizados.
- Principais campos:
  - `scan_id` (PK): Identificador do histórico.
  - `dep_cpf`: FK para `dependente`.

---

**13. `sms_handler`**
- Contém informações sobre o envio de SMS.
- Principais campos:
  - `sms_code` (PK): Código único do SMS.
  - `phone_user`: Número de telefone do usuário.
  - `cpf_dep`: FK para `dependente`.

---

**Relacionamentos**
- **Chaves Primárias (PK)**: Identificadores únicos para registros.
- **Chaves Estrangeiras (FK)**: Conectam tabelas relacionadas, como:
  - `responsavel -> planos`: Cada responsável pode estar associado a um plano.
  - `dependente -> responsavel`: Cada dependente é vinculado a um responsável.
  - `terceiro -> enderecos_terceiro`: Cada terceiro pode ter um endereço associado.

---

## Conclusão

A divisão modular e as práticas adotadas tornam o sistema mais:

* Organizado: Estrutura separada por responsabilidades e entidades.
* Seguro: Uso de JWT para autenticação e autorização.
* Manutenível: Facilidade em localizar e modificar partes do código.
* Padronizado: Formato de resposta consistente para o front-end.

