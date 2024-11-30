

# Fluxo do Back-end

O back-end do sistema é estruturado de forma modular e organizado em camadas, permitindo fácil manutenção, escalabilidade e separação de responsabilidades.

---

## Estrutura do Fluxo

### 1. **Controller**
- Responsável por gerenciar as chamadas aos endpoints e definir as URLs acessíveis pelo cliente.
- Recebe os **DTOs** (Data Transfer Objects) para processar as requisições:
  - **POST, PUT, DELETE** recebem **Commands** e retornam **Results**.
  - **GET** recebem **Querys** e retornam **ViewModels**.
- Encapsula as respostas no `StatusResponseViewModel`, padronizando a comunicação com o front-end.

#### Exemplo:

```java
@RestController
@RequestMapping("/api/dependent")
@Tag(name = "Dependent", description = "Endpoints para lidar com Dependentes.")
public class DependentController {

    private final DependentHandler handler;

    @Autowired
    public DependentController(DependentHandler handler) {
        this.handler = handler;
    }

    @GetMapping(
            value = "/commonuser/findAll",
            produces = {MediaType.APPLICATION_JSON, MediaType.APPLICATION_XML, MediaType.APPLICATION_YML})
    @Operation(summary = "Finds all Dependents", description = "Finds all Dependents",
            tags = {"Dependent"},
            responses = {
                    @ApiResponse(description = "Success", responseCode = "200",
                            content = {
                                    @Content(
                                            mediaType = "application/json",
                                            array = @ArraySchema(schema = @Schema(implementation = NewDependentCommand.class)
                                            )
                                    )
                            }),
                    @ApiResponse(description = "Bad Request", responseCode = "400", content = @Content),
                    @ApiResponse(description = "Unauthorized", responseCode = "401", content = @Content),
                    @ApiResponse(description = "Not Found", responseCode = "404", content = @Content),
                    @ApiResponse(description = "Internal Error", responseCode = "500", content = @Content),
            })
    public ResponseEntity<StatusResponseViewModel<PagedModel<EntityModel<NewDependentViewModel>>>> findAll(
            @RequestParam(value = "page", defaultValue = "0") Integer page,
            @RequestParam(value = "size", defaultValue = "12") Integer size,
            @RequestParam(value = "direction", defaultValue = "asc") String direction
    ) {
        var response = handler.handleFindAll(PageRequest.of(page, size, Sort.by("desc".equals(direction) ? Sort.Direction.DESC : Sort.Direction.ASC, "nomeDep")));

        return response;
    }
}
```

### Handler

Centraliza a lógica de tratamento de exceções e erros.
Garante que os erros sejam processados de forma consistente e retornados ao cliente com o formato esperado.
Exemplo:

```java
Service
public class DependentHandler {

    private static final String SUCESSO = "Sucesso";
    private static final String ERRO = "Erro";
    private static final String ERRO_INTERNO = "Erro interno";
    private static final String NO_DEPENDENT = "Nenhum dependente encontrado.";
    private static final String UNKNOWN_ERROR = "Um erro inesperado aconteceu.";

    private final IDependentService dependentService;

    @Autowired
    public DependentHandler(IDependentService dependentService) {
        this.dependentService = dependentService;
    }

    public ResponseEntity<StatusResponseViewModel<PagedModel<EntityModel<NewDependentViewModel>>>> handleFindAll(Pageable pageable) {
        StatusResponseViewModel errorResponse;

        try {
            var response = dependentService.findAll(pageable);

            if (response != null) {
                errorResponse = new StatusResponseViewModel(response, SUCESSO, "Dependentes encontrados com sucesso.", HttpStatus.OK.value(), true);
                return ResponseEntity.status(HttpStatus.OK).body(errorResponse);
            } else {
                errorResponse = new StatusResponseViewModel(null, ERRO, NO_DEPENDENT, HttpStatus.BAD_REQUEST.value(), false);
                return ResponseEntity.status(HttpStatus.OK).body(errorResponse);
            }
        } catch (Exception e) {
            errorResponse = new StatusResponseViewModel(null, UNKNOWN_ERROR, e.getMessage(), HttpStatus.INTERNAL_SERVER_ERROR.value(), false);
            return ResponseEntity.status(HttpStatus.OK).body(errorResponse);
        }
    }
}
```

### Service
Contém a lógica de negócio principal.
Processa os dados recebidos pelo Controller, chama os Repositories para interagir com o banco de dados e retorna os resultados.
Exemplo:

```java
@Service
public class DependentService implements IDependentService {
    private static final String NO_RECORDS = "No records found for this ID!";
    private final Logger logger = Logger.getLogger(DependentService.class.getName());
    private final IDependentRepository repository;
    private final PagedResourcesAssembler<NewDependentViewModel> assembler;

    @Autowired
    public DependentService(IDependentRepository repository,
                            PagedResourcesAssembler<NewDependentViewModel> assembler) {
        this.repository = repository;
        this.assembler = assembler;
    }

    public PagedModel<EntityModel<NewDependentViewModel>> findAll(Pageable pageable) {
        PagedModel<EntityModel<NewDependentViewModel>> response = null;

        try {
            logger.info("Finding all dependents!");

            var dependentPage = repository.findAll(pageable);
            var dependentVosPage = dependentPage.map(p -> DozerMapper.parseObject(p, NewDependentViewModel.class));
            dependentVosPage.map(p -> p.add(linkTo(methodOn(DependentController.class).findById(p.getKey())).withSelfRel()));

            Link link = linkTo(methodOn(DependentController.class).findAll(pageable.getPageNumber(), pageable.getPageSize(), "asc")).withSelfRel();
            response = assembler.toModel(dependentVosPage, link);
        } catch (Exception e) {
            return null;
        }

        return response;
    }
}
```

### Repositories
Responsável pela interação com o banco de dados.
Utiliza a API do JPA para executar consultas e persistir dados.

Exemplo:

```java
@Repository
public interface IDependentRepository extends JpaRepository<Dependent, String> {
    @Query("SELECT d FROM Dependent d WHERE d.cpfResDep LIKE :cpfResDep")
    Page<Dependent> findDependentsByCpfRes(@Param("cpfResDep") String cpfResDep, Pageable pageable);
}

```

### Divisão de Pastas por Entidades

O código está organizado em pastas separadas por entidades, cada uma contendo seus respectivos componentes (Controllers, Services, Repositories, etc.). As entidades incluem:

1. Dependent
2. Responsible
3. DeviceStorage
4. Email
5. Sms
6. Notification
7. ScanHistory

Exemplo de Estrutura de Pastas:

```
src/
├── main/
│   ├── java/org/example/biomedbacktdd/
│   │   ├── controllers/
│   │   │   ├── DependentController.java
│   │   │   └── ResponsibleController.java
│   │   ├── handlers/
│   │   │   └── ExceptionHandler.java
│   │   ├── services/
│   │   │   ├── DependentService.java
│   │   │   └── ResponsibleService.java
│   │   ├── repositories/
│   │   │   ├── DependentRepository.java
│   │   │   └── ResponsibleRepository.java
│   │   ├── dtos/
│   │   │   ├── commands/
│   │   │   │   └── DependentCommand.java
│   │   │   ├── queries/
│   │   │   │   └── DependentQuery.java
│   │   │   ├── results/
│   │   │   │   └── DependentResult.java
│   │   │   └── viewmodels/
│   │   │       └── StatusResponseViewModel.java
│   │   └── util/
│   │       ├── Paths.java
│   │       └── Roles.java
```

### Segurança com JWT
Todos os endpoints consomem um Token JWT providenciado por um serviço de autenticação externo. O Spring Security é configurado para validar o token e aplicar restrições de acesso com base nos papéis (Roles).

### Configuração de Segurança

```java
http
    .authorizeRequests()
        .requestMatchers(Paths.DEP_ADMIN_PATH.getPath() + "/**",
                         Paths.RES_ADMIN_PATH.getPath() + "/**").hasRole(Roles.ADMIN.getRole())
        .requestMatchers(Paths.DEP_MANAGER_PATH.getPath() + "/**",
                         Paths.RES_MANAGER_PATH.getPath() + "/**").hasAnyRole(Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole())
        .requestMatchers(Paths.RES_COMMONUSER_PATH.getPath() + "/**").hasAnyRole(Roles.RESPONSAVEL.getRole(), Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole());
```

### Paths

Define as rotas utilizadas no sistema, organizadas por entidade e tipo de permissão.

Código:

```java
package org.example.biomedbacktdd.util;

public enum Paths {
    DEP_ADMIN_PATH("/api/dependent/admin"),
    DEP_MANAGER_PATH("/api/dependent/manager"),
    DEP_COMMONUSER_PATH("/api/dependent/commonuser"),
    RES_ADMIN_PATH("/api/responsible/admin"),
    RES_MANAGER_PATH("/api/responsible/manager"),
    RES_COMMONUSER_PATH("/api/responsible/commonuser");

    private final String path;

    Paths(String path) {
        this.path = path;
    }

    public String getPath() {
        return path;
    }
}
```

### Roles

Define os papéis utilizados para controle de acesso no sistema.

Código:

```java
package org.example.biomedbacktdd.util;

public enum Roles {
    ADMIN("ADMIN"),
    CUIDADOR("CUIDADOR"),
    RESPONSAVEL("RESPONSAVEL");

    private final String role;

    Roles(String role) {
        this.role = role;
    }

    public String getRole() {
        return role;
    }
}
```

### DTO de Retorno Padrão

Todos os endpoints retornam respostas encapsuladas no StatusResponseViewModel. Isso garante uniformidade no formato das respostas enviadas ao front-end.

Exemplo de DTO:

```java
public class StatusResponseViewModel<T> {
    private T responseContent;
    private String infoMessage;
    private String statusMessage;
    private int status;
    private Boolean isOk;

    // Getters, setters, constructors, equals, and hashCode...
}
```

## Diagramas de Código

### Fluxo do dependente

![image](https://github.com/user-attachments/assets/0ae0ecdd-9096-453e-9c99-5cdfb14eb78e)

Este diagrama descreve a estrutura e as interações entre os componentes relacionados ao gerenciamento de dependentes no sistema. Ele segue um padrão de camadas e destaca o uso de interfaces, serviços e exceções para manipulação dos dados.

### **Componentes e Relacionamentos**

**Interfaces**
- **IDependentRepository**
  - Define a interface para as operações de repositório relacionadas aos dependentes.
  - Implementada pelo `DependentService` para acessar dados do repositório.

- **IDependentService**
  - Define a interface para os serviços relacionados ao gerenciamento de dependentes.
  - Implementada pelo `DependentService` para realizar as operações de serviço.

---

**Exceções**
- **ResourceNotFoundException**
  - Lançada quando um recurso solicitado não é encontrado no repositório.
  - Utilizada pelo `DependentService`.

- **RequiredObjectIsNullException**
  - Lançada quando um objeto obrigatório é passado como nulo durante uma operação.
  - Utilizada pelo `DependentService` para validação de entrada.

---

**Classes**
- **DependentService**
  - Implementa `IDependentService`.
  - Interage com o `IDependentRepository` para acessar e manipular dados dos dependentes.
  - Realiza validações e pode lançar exceções como `ResourceNotFoundException` e `RequiredObjectIsNullException`.

- **DependentHandler**
  - Atua como um middleware entre o `DependentService` e o `DependentController`.
  - Gerencia chamadas de serviço e lida com exceções, delegando operações para o `DependentService`.

- **DependentController**
  - Controlador que expõe endpoints para operações relacionadas aos dependentes.
  - Utiliza o `DependentHandler` para processar as requisições.

---

**Fluxo de Operações**
1. O **DependentController** recebe a requisição de um cliente.
2. A requisição é delegada ao **DependentHandler**, que interage com o **DependentService**.
3. O **DependentService** utiliza o **IDependentRepository** para acessar ou manipular dados no repositório.
4. Durante o processamento:
   - Se o recurso não for encontrado, uma `ResourceNotFoundException` é lançada.
   - Se um objeto obrigatório for nulo, uma `RequiredObjectIsNullException` é lançada.
5. O resultado ou uma exceção é retornado ao controlador, que envia a resposta apropriada ao cliente.

---

**Objetivo Geral**
O diagrama demonstra uma arquitetura limpa e modular, separando responsabilidades entre controle, manipulação de dados e serviços. O uso de exceções específicas e interfaces promove robustez e manutenibilidade no código.

### Fluxo do responsável

![image](https://github.com/user-attachments/assets/6823b3e0-0b8a-4100-8e33-c486da813d3e)

Este diagrama descreve a estrutura e as interações entre os componentes responsáveis pelo gerenciamento de responsáveis no sistema. Ele utiliza uma arquitetura em camadas, com controladores, serviços, handlers e repositórios para organizar as responsabilidades.

### **Componentes e Relacionamentos**

**Interfaces**
- **IResponsibleRepository**
  - Define a interface para as operações de repositório relacionadas aos responsáveis.
  - Implementada pelo `ResponsibleService` para acessar dados persistidos.

- **IResponsibleService**
  - Define a interface para os serviços relacionados ao gerenciamento de responsáveis.
  - Implementada pelo `ResponsibleService` para realizar operações específicas.

---

**Exceções**
- **ResourceNotFoundException**
  - Lançada quando um recurso solicitado (responsável) não é encontrado no repositório.
  - Utilizada pelo `ResponsibleService`.

- **RequiredObjectIsNullException**
  - Lançada quando um objeto necessário é passado como nulo em uma operação.
  - Utilizada pelo `ResponsibleService` para validação de entrada.

---

**Classes**
- **ResponsibleService**
  - Implementa `IResponsibleService`.
  - Interage com o `IResponsibleRepository` para realizar operações de criação, leitura, atualização e exclusão de responsáveis.
  - Lança exceções como `ResourceNotFoundException` e `RequiredObjectIsNullException` para tratar erros durante as operações.

- **ResponsibleHandler**
  - Atua como intermediário entre o `ResponsibleService` e o `ResponsibleController`.
  - Gerencia chamadas de serviço e lida com exceções, delegando operações ao `ResponsibleService`.

- **ResponsibleController**
  - Controlador que expõe endpoints para operações relacionadas aos responsáveis.
  - Utiliza o `ResponsibleHandler` para processar as requisições recebidas.

---

**Fluxo de Operações**
1. O **ResponsibleController** recebe uma requisição do cliente.
2. A requisição é passada para o **ResponsibleHandler**, que delega a execução para o **ResponsibleService**.
3. O **ResponsibleService** utiliza o **IResponsibleRepository** para realizar operações com os dados persistidos.
4. Durante o processamento:
   - Caso um recurso não seja encontrado, uma `ResourceNotFoundException` é lançada.
   - Caso algum dado necessário seja nulo, uma `RequiredObjectIsNullException` é lançada.
5. O resultado ou a exceção gerada é retornada ao controlador, que envia uma resposta ao cliente.

---

**Objetivo Geral**
Este diagrama demonstra uma arquitetura modular e bem definida, separando claramente responsabilidades e promovendo manutenibilidade. O uso de exceções específicas melhora a robustez do sistema, enquanto a divisão em camadas facilita a escalabilidade e testes.

### Fluxo de armazenamento do dispositivo (Responsável)

![image](https://github.com/user-attachments/assets/babf554a-555d-4a8e-9755-70e3fccb2b46)

Este diagrama apresenta a estrutura e interações entre os componentes responsáveis pelo gerenciamento de armazenamento de dispositivos no sistema. A arquitetura segue um padrão em camadas, promovendo modularidade e separação de responsabilidades.

### **Componentes e Relacionamentos**

**Interfaces**
- **IDeviceStorageRepository**
  - Define a interface para operações de repositório relacionadas ao armazenamento de dispositivos.
  - Implementada pelo `DeviceStorageService` para persistência e consulta de dados.

- **IDeviceStorageService**
  - Define a interface para serviços relacionados ao gerenciamento de armazenamento de dispositivos.
  - Implementada pelo `DeviceStorageService`.

---

**Exceções**
- **ServiceException**
  - Representa exceções genéricas lançadas pelos serviços.
  - Utilizada pelo `DeviceStorageService` para sinalizar falhas específicas no processamento.

---

**Classes**
- **DeviceStorage**
  - Modelo de dados que representa informações sobre dispositivos armazenados.
  - Instâncias criadas e manipuladas pelo `DeviceStorageService`.

- **DeviceStorageService**
  - Implementa `IDeviceStorageService`.
  - Interage com o `IDeviceStorageRepository` para realizar operações como criação, consulta e atualização de dispositivos.
  - Lança `ServiceException` em caso de erros durante as operações.

- **DeviceStorageHandler**
  - Atua como intermediário entre o `DeviceStorageService` e o `DeviceStorageController`.
  - Gerencia chamadas de serviço e manipula exceções, delegando operações ao `DeviceStorageService`.

- **DeviceStorageController**
  - Exposição de endpoints para operações relacionadas ao armazenamento de dispositivos.
  - Utiliza o `DeviceStorageHandler` para processar requisições recebidas.

---

**Fluxo de Operações**
1. O **DeviceStorageController** recebe uma requisição do cliente.
2. A requisição é delegada ao **DeviceStorageHandler**, que interage com o **DeviceStorageService** para processar a operação.
3. O **DeviceStorageService** utiliza o **IDeviceStorageRepository** para acessar ou modificar dados relacionados ao armazenamento de dispositivos.
4. Durante o processamento:
   - Caso ocorra algum erro, uma `ServiceException` é lançada.
5. O resultado ou a exceção é retornado ao controlador, que envia a resposta ao cliente.

---

**Objetivo Geral**
Este diagrama demonstra uma estrutura organizada e modular para gerenciar o armazenamento de dispositivos, com foco na separação de responsabilidades e manutenibilidade. A camada de serviço lida com lógica de negócio, enquanto os controladores e handlers gerenciam a comunicação com os clientes e o tratamento de exceções.

### Fluxo de interações do e-mail

![image](https://github.com/user-attachments/assets/fab57516-74da-4686-a150-379d02ae1fcd)

Este diagrama apresenta a estrutura e as interações entre os componentes relacionados ao gerenciamento de e-mails no sistema. Ele segue uma arquitetura em camadas, com interfaces, serviços, handlers e controladores trabalhando em conjunto para organizar e processar operações de e-mail.

### **Componentes e Relacionamentos**

**Interfaces**
- **IEmailRepository**
  - Define a interface para operações de repositório relacionadas a e-mails.
  - Utilizada pelo `EmailService` para persistir e consultar informações de e-mails.

- **IEmailService**
  - Define a interface para os serviços relacionados ao gerenciamento de e-mails.
  - Implementada pelo `EmailService`.

---

**Exceções**
- **ResourceNotFoundException**
  - Lançada quando um recurso de e-mail solicitado não é encontrado no repositório.
  - Utilizada pelo `EmailService`.

- **RequiredObjectIsNullException**
  - Lançada quando um objeto obrigatório em uma operação é nulo.
  - Utilizada pelo `EmailService` para validar entradas de dados.

---

**Classes**
- **EmailService**
  - Implementa `IEmailService`.
  - Realiza operações de e-mails como criação, consulta e atualização.
  - Interage com o `IEmailRepository` para acesso e manipulação dos dados.
  - Lança `ResourceNotFoundException` e `RequiredObjectIsNullException` em caso de erros.

- **EmailHandler**
  - Atua como intermediário entre o `EmailService` e o `EmailController`.
  - Gerencia chamadas ao serviço e manipula exceções, delegando tarefas ao `EmailService`.

- **EmailController**
  - Exposição de endpoints relacionados a operações de e-mail.
  - Utiliza o `EmailHandler` para processar as requisições recebidas.

---

**Fluxo de Operações**
1. O **EmailController** recebe uma requisição do cliente.
2. A requisição é passada para o **EmailHandler**, que delega a execução ao **EmailService**.
3. O **EmailService** utiliza o **IEmailRepository** para acessar ou manipular os dados de e-mails.
4. Durante o processamento:
   - Caso um recurso de e-mail não seja encontrado, uma `ResourceNotFoundException` é lançada.
   - Caso algum dado obrigatório seja nulo, uma `RequiredObjectIsNullException` é lançada.
5. O resultado ou a exceção é retornado ao controlador, que envia a resposta ao cliente.

---

**Objetivo Geral**
O diagrama demonstra uma estrutura modular e bem organizada para operações relacionadas ao gerenciamento de e-mails. A separação de responsabilidades entre serviços, handlers e controladores promove manutenibilidade e escalabilidade, enquanto o uso de exceções específicas garante robustez no tratamento de erros.

### Fluxo de Criptografia

![image](https://github.com/user-attachments/assets/804e8589-5493-4eb0-89f8-f8de53612b2d)

Este diagrama descreve a arquitetura dos componentes relacionados ao processamento de mensagens criptografadas e descriptografadas no sistema. Ele destaca as interações entre os controladores, handlers e serviços responsáveis por operações de codificação.

### **Componentes e Relacionamentos**

**Interfaces**
- **IEncodingService**
  - Define a interface para os serviços de codificação.
  - Implementada pelo `EncodingService`.

---

**Modelos de Resultado**
- **EncryptedMessageResult**
  - Representa o resultado de uma operação de criptografia.
  - Criado pelo `EncodingService`.

- **DecryptedMessageResult**
  - Representa o resultado de uma operação de descriptografia.
  - Criado pelo `EncodingService`.

- **StatusResponseViewModel<T>**
  - Um modelo genérico que encapsula o status e o resultado de uma operação.
  - Utilizado para padronizar as respostas retornadas ao cliente.

---

**Classes**
- **EncodingService**
  - Implementa `IEncodingService`.
  - Processa mensagens, realizando operações de criptografia e descriptografia.
  - Retorna instâncias de `EncryptedMessageResult` ou `DecryptedMessageResult` conforme o caso.

- **EncodingHandler**
  - Atua como intermediário entre o `EncodingService` e o `EncodingController`.
  - Gerencia as chamadas ao serviço de codificação e prepara os resultados para o controlador.

- **EncodingController**
  - Controlador que expõe endpoints para operações de codificação e decodificação de mensagens.
  - Utiliza o `EncodingHandler` para processar as requisições recebidas.

---

**Fluxo de Operações**
1. O **EncodingController** recebe uma requisição para criptografar ou descriptografar uma mensagem.
2. A requisição é encaminhada para o **EncodingHandler**, que delega a operação ao **EncodingService**.
3. O **EncodingService** processa a mensagem:
   - Criptografa ou descriptografa o conteúdo.
   - Gera um `EncryptedMessageResult` ou `DecryptedMessageResult` com os dados processados.
4. O resultado é encapsulado em um `StatusResponseViewModel<T>` pelo **EncodingHandler** e retornado ao controlador.
5. O **EncodingController** envia a resposta ao cliente, incluindo o status da operação e o resultado.

---

**Objetivo Geral**
O diagrama apresenta uma arquitetura modular para operações de codificação e decodificação de mensagens. A separação de responsabilidades entre controladores, handlers e serviços garante uma estrutura organizada, promovendo facilidade de manutenção e escalabilidade.

### Fluxo de Notificação

![image](https://github.com/user-attachments/assets/8b7a7ad6-4722-4a07-8dcd-7845ac05561d)

Este diagrama apresenta a arquitetura completa dos componentes responsáveis pelo gerenciamento de notificações no sistema. Ele inclui serviços, handlers, controladores e modelos relacionados à manipulação de notificações, armazenamento e requisições.

### **Componentes e Relacionamentos**

**Interfaces**
- **INotificationStorageRepository**
  - Define a interface para as operações de armazenamento de notificações.
  - Implementada pelo `NotificationStorageService` para acessar os dados persistidos.

- **INotificationStorageService**
  - Define a interface para os serviços de armazenamento de notificações.
  - Implementada pelo `NotificationStorageService`.

- **INotificationRequestService**
  - Define a interface para os serviços de requisições de notificações.
  - Implementada pelo `NotificationRequestService`.

- **INotificationFacadeService**
  - Define a interface para os serviços de integração de funcionalidades relacionadas a notificações.
  - Implementada pelo `NotificationFacadeService`.

---

**Modelos**
- **NotificationStorage**
  - Representa o modelo de dados para notificações armazenadas.
  - Manipulado pelo `NotificationStorageService`.

- **NotificationRequest**
  - Representa o modelo de dados para requisições de notificações.
  - Utilizado pelo `NotificationRequestService`.

- **NotificationStorageCommand**
  - Modelo de comando para armazenamento de notificações.
  - Criado e manipulado pelo `NotificationStorageService`.

- **StatusResponseViewModel<T>**
  - Um modelo genérico que encapsula o status e o resultado de uma operação.
  - Utilizado para padronizar as respostas ao cliente.

---

**Serviços**
- **NotificationStorageService**
  - Implementa `INotificationStorageService`.
  - Gerencia o armazenamento e manipulação de notificações persistidas.
  - Interage com o `INotificationStorageRepository`.

- **NotificationRequestService**
  - Implementa `INotificationRequestService`.
  - Gerencia requisições de notificações.
  - Utiliza dados de `NotificationRequest` e retorna respostas padronizadas.

- **NotificationFacadeService**
  - Implementa `INotificationFacadeService`.
  - Agrega funcionalidades de armazenamento e requisições em uma única camada de serviço.

---

**Handlers**
- **NotificationStorageHandler**
  - Intermediário entre o `NotificationStorageService` e o controlador.
  - Gerencia operações relacionadas ao armazenamento de notificações.

- **NotificationRequestHandler**
  - Gerencia operações de requisições de notificações e delega tarefas ao `NotificationRequestService`.

- **NotificationFacadeHandler**
  - Intermediário entre o `NotificationFacadeService` e o controlador.
  - Gerencia a integração de funcionalidades relacionadas às notificações.

---

**Controladores**
- **NotificationStorageController**
  - Exposição de endpoints para operações de armazenamento de notificações.
  - Utiliza o `NotificationStorageHandler`.

- **NotificationRequestController**
  - Exposição de endpoints para requisições de notificações.
  - Utiliza o `NotificationRequestHandler`.

- **NotificationFacadeController**
  - Exposição de endpoints para funcionalidades integradas relacionadas a notificações.
  - Utiliza o `NotificationFacadeHandler`.

---

**Exceções**
- **ServiceException**
  - Lançada para sinalizar falhas em operações de serviços.

---

**Fluxo de Operações**
1. O controlador (`NotificationStorageController`, `NotificationRequestController` ou `NotificationFacadeController`) recebe a requisição do cliente.
2. A requisição é passada para o handler correspondente (`NotificationStorageHandler`, `NotificationRequestHandler` ou `NotificationFacadeHandler`).
3. O handler delega a execução ao serviço correspondente (`NotificationStorageService`, `NotificationRequestService` ou `NotificationFacadeService`).
4. O serviço utiliza os repositórios ou executa a lógica de negócio para realizar a operação.
5. Em caso de erro, uma `ServiceException` é lançada.
6. O resultado ou erro é encapsulado em um `StatusResponseViewModel<T>` e retornado ao cliente.

---

**Objetivo Geral**
Este diagrama demonstra a estrutura completa e modular para gerenciamento de notificações no sistema. Ele promove organização, manutenibilidade e escalabilidade, com uma clara separação de responsabilidades entre controladores, handlers, serviços e repositórios.

### Fluxo de salvar o scan da pulseira

![image](https://github.com/user-attachments/assets/dcda90b5-2832-4e62-8d99-aa433eae5580)

Este diagrama apresenta a arquitetura dos componentes relacionados ao histórico de escaneamento no sistema. Ele inclui os modelos, controladores, handlers e repositórios necessários para registrar e exibir o histórico de interações.

### **Componentes e Relacionamentos**

**Interfaces**
- **IScanHistoryRepository**
  - Define a interface para as operações de repositório relacionadas ao histórico de escaneamentos.
  - Utilizada pelo handler para persistir ou consultar os dados históricos.

---

**Modelos**
- **ScanHistoryCommand**
  - Modelo de comando utilizado para criar ou atualizar registros de histórico de escaneamento.

- **ScanHistory**
  - Representa os dados relacionados a um histórico de escaneamento no sistema.
  - Manipulado e persistido no repositório.

- **ScanHistoryViewModel**
  - Modelo de visualização que encapsula os dados do histórico para exibição.

- **StatusResponseViewModel<T>**
  - Modelo genérico que encapsula o status da operação e os resultados.
  - Utilizado para padronizar as respostas do controlador.

---

**Classes**
- **ScanHistoryHandler**
  - Intermediário entre o controlador e o repositório.
  - Gerencia as requisições relacionadas ao histórico de escaneamento e delega operações ao repositório.
  - Retorna os resultados ou encapsula erros em modelos de resposta padronizados.

- **ScanHistoryController**
  - Controlador que expõe os endpoints para manipulação e consulta do histórico de escaneamentos.
  - Utiliza o `ScanHistoryHandler` para processar as requisições recebidas.

---

**Fluxo de Operações**
1. O **ScanHistoryController** recebe uma requisição para registrar ou consultar um histórico de escaneamento.
2. A requisição é encaminhada ao **ScanHistoryHandler**, que delega a operação ao repositório através do **IScanHistoryRepository**.
3. Os dados são processados:
   - No caso de registro, é criado um `ScanHistoryCommand` para persistência.
   - No caso de consulta, os dados são encapsulados em um `ScanHistoryViewModel`.
4. O resultado é encapsulado em um `StatusResponseViewModel<T>` pelo handler e retornado ao controlador.
5. O controlador envia a resposta final ao cliente, com status e resultados da operação.

---

**Objetivo Geral**
Este diagrama descreve uma estrutura organizada para o gerenciamento do histórico de escaneamentos no sistema. A arquitetura modular, com separação clara de responsabilidades, facilita a escalabilidade e a manutenção do código, além de garantir respostas padronizadas e uma experiência consistente para o cliente.

### Fluxo de gerenciamento de SMS

![image](https://github.com/user-attachments/assets/50d6e85c-251c-4fff-ac36-f04d0069bcc0)

Este diagrama apresenta a arquitetura dos componentes responsáveis pelo gerenciamento de envio e processamento de SMS no sistema. Ele descreve as interações entre serviços, handlers, controladores e repositórios, além de destacar os modelos e exceções utilizadas.

### **Componentes e Relacionamentos**

**Interfaces**
- **ISmsHandlerRepository**
  - Define a interface para as operações de repositório relacionadas ao gerenciamento de SMS.
  - Utilizada pelo `SmsHandlerService` para acessar dados persistidos.

- **ISmsHandlerService**
  - Define a interface para os serviços de manipulação de SMS.
  - Implementada pelo `SmsHandlerService`.

---

**Modelos**
- **StatusResponseViewModel<T>**
  - Um modelo genérico que encapsula o status de uma operação e os resultados.
  - Utilizado para padronizar as respostas retornadas ao cliente.

---

**Classes**
- **SmsHandlerService**
  - Implementa `ISmsHandlerService`.
  - Realiza operações de envio e processamento de SMS.
  - Interage com o `ISmsHandlerRepository` para acessar ou modificar dados persistidos.
  - Lança exceções como `ResourceNotFoundException` e `RequiredObjectIsNullException` para tratar erros.

- **SmsHandlerHandler**
  - Atua como intermediário entre o `SmsHandlerService` e o `SmsHandlerController`.
  - Gerencia chamadas de serviço e manipula exceções, delegando operações ao `SmsHandlerService`.

- **SmsHandlerController**
  - Controlador que expõe os endpoints para operações de envio e manipulação de SMS.
  - Utiliza o `SmsHandlerHandler` para processar as requisições recebidas.

---

**Exceções**
- **ResourceNotFoundException**
  - Lançada quando um recurso de SMS solicitado não é encontrado no repositório.
  - Utilizada pelo `SmsHandlerService`.

- **RequiredObjectIsNullException**
  - Lançada quando um objeto necessário para a operação de SMS é passado como nulo.
  - Utilizada pelo `SmsHandlerService` para validação de entrada.

---

**Fluxo de Operações**
1. O **SmsHandlerController** recebe uma requisição de envio ou processamento de SMS.
2. A requisição é encaminhada ao **SmsHandlerHandler**, que delega a operação ao **SmsHandlerService**.
3. O **SmsHandlerService** utiliza o **ISmsHandlerRepository** para acessar ou modificar os dados.
4. Durante o processamento:
   - Caso o recurso não seja encontrado, uma `ResourceNotFoundException` é lançada.
   - Caso algum dado necessário seja nulo, uma `RequiredObjectIsNullException` é lançada.
5. O resultado é encapsulado em um `StatusResponseViewModel<T>` pelo handler e retornado ao controlador.
6. O controlador envia a resposta ao cliente, com o status e os resultados da operação.
---

**Objetivo Geral**
Este diagrama demonstra uma estrutura robusta e modular para o gerenciamento de SMS no sistema. A separação de responsabilidades entre controladores, handlers e serviços facilita a escalabilidade e manutenibilidade do código, enquanto o uso de exceções específicas promove a robustez no tratamento de erros.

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

