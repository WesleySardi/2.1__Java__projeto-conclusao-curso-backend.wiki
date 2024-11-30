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
public class DependentController {

    @PostMapping("/register")
    public ResponseEntity<StatusResponseViewModel<Result>> registerDependent(@RequestBody DependentCommand command) {
        Result result = dependentService.register(command);
        return ResponseEntity.ok(new StatusResponseViewModel<>(result, "Success", "Dependent registered", 200, true));
    }
}
```

### 2. Handler
Centraliza a lógica de tratamento de exceções e erros.
Garante que os erros sejam processados de forma consistente e retornados ao cliente com o formato esperado.

```java
@ControllerAdvice
public class ExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<StatusResponseViewModel<?>> handleEntityNotFound(EntityNotFoundException ex) {
        return ResponseEntity.status(404).body(
            new StatusResponseViewModel<>(null, "Error", ex.getMessage(), 404, false)
        );
    }
}
```

3. Service
Contém a lógica de negócio principal.
Processa os dados recebidos pelo Controller, chama os Repositories para interagir com o banco de dados e retorna os resultados.

```java
@Service
public class DependentService {

    @Autowired
    private DependentRepository repository;

    public Result register(DependentCommand command) {
        Dependent dependent = new Dependent(command.getName(), command.getAge());
        repository.save(dependent);
        return new Result("Dependent created successfully");
    }
}
```

4. Repositories
Responsável pela interação com o banco de dados.
Utiliza a API do JPA para executar consultas e persistir dados.

```java
@Repository
public interface DependentRepository extends JpaRepository<Dependent, Long> {
    Optional<Dependent> findByName(String name);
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

Segurança com JWT

Todos os endpoints consomem um Token JWT providenciado por um serviço de autenticação externo. O Spring Security é configurado para validar o token e aplicar restrições de acesso com base nos papéis (Roles).

Configuração de Segurança

http
    .authorizeRequests()
        .requestMatchers(Paths.DEP_ADMIN_PATH.getPath() + "/**",
                         Paths.RES_ADMIN_PATH.getPath() + "/**").hasRole(Roles.ADMIN.getRole())
        .requestMatchers(Paths.DEP_MANAGER_PATH.getPath() + "/**",
                         Paths.RES_MANAGER_PATH.getPath() + "/**").hasAnyRole(Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole())
        .requestMatchers(Paths.RES_COMMONUSER_PATH.getPath() + "/**").hasAnyRole(Roles.RESPONSAVEL.getRole(), Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole());

Classes Utilizadas no Spring Security

Paths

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

Segue o arquivo .md consolidado com toda a explicação do fluxo do back-end, incluindo as classes Paths e Roles e seu uso no Spring Security.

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
public class DependentController {

    @PostMapping("/register")
    public ResponseEntity<StatusResponseViewModel<Result>> registerDependent(@RequestBody DependentCommand command) {
        Result result = dependentService.register(command);
        return ResponseEntity.ok(new StatusResponseViewModel<>(result, "Success", "Dependent registered", 200, true));
    }
}
```

### Handler

Centraliza a lógica de tratamento de exceções e erros.
Garante que os erros sejam processados de forma consistente e retornados ao cliente com o formato esperado.
Exemplo:

```java
@ControllerAdvice
public class ExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<StatusResponseViewModel<?>> handleEntityNotFound(EntityNotFoundException ex) {
        return ResponseEntity.status(404).body(
            new StatusResponseViewModel<>(null, "Error", ex.getMessage(), 404, false)
        );
    }
}
```

### Service
Contém a lógica de negócio principal.
Processa os dados recebidos pelo Controller, chama os Repositories para interagir com o banco de dados e retorna os resultados.
Exemplo:

```java
@Service
public class DependentService {

    @Autowired
    private DependentRepository repository;

    public Result register(DependentCommand command) {
        Dependent dependent = new Dependent(command.getName(), command.getAge());
        repository.save(dependent);
        return new Result("Dependent created successfully");
    }
}
```

### Repositories
Responsável pela interação com o banco de dados.
Utiliza a API do JPA para executar consultas e persistir dados.

Exemplo:

```java
@Repository
public interface DependentRepository extends JpaRepository<Dependent, Long> {
    Optional<Dependent> findByName(String name);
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

css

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

```
http
    .authorizeRequests()
        .requestMatchers(Paths.DEP_ADMIN_PATH.getPath() + "/**",
                         Paths.RES_ADMIN_PATH.getPath() + "/**").hasRole(Roles.ADMIN.getRole())
        .requestMatchers(Paths.DEP_MANAGER_PATH.getPath() + "/**",
                         Paths.RES_MANAGER_PATH.getPath() + "/**").hasAnyRole(Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole())
        .requestMatchers(Paths.RES_COMMONUSER_PATH.getPath() + "/**").hasAnyRole(Roles.RESPONSAVEL.getRole(), Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole());
```

Classes Utilizadas no Spring Security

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

### Conclusão

A divisão modular e as práticas adotadas tornam o sistema mais:

* Organizado: Estrutura separada por responsabilidades e entidades.
* Seguro: Uso de JWT para autenticação e autorização.
* Manutenível: Facilidade em localizar e modificar partes do código.
* Padronizado: Formato de resposta consistente para o front-end.


