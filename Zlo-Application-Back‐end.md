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

@ControllerAdvice
public class ExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<StatusResponseViewModel<?>> handleEntityNotFound(EntityNotFoundException ex) {
        return ResponseEntity.status(404).body(
            new StatusResponseViewModel<>(null, "Error", ex.getMessage(), 404, false)
        );
    }
}

3. Service
Contém a lógica de negócio principal.
Processa os dados recebidos pelo Controller, chama os Repositories para interagir com o banco de dados e retorna os resultados.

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

4. Repositories
Responsável pela interação com o banco de dados.
Utiliza a API do JPA para executar consultas e persistir dados.

@Repository
public interface DependentRepository extends JpaRepository<Dependent, Long> {
    Optional<Dependent> findByName(String name);
}


Divisão de Pastas por Entidades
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




