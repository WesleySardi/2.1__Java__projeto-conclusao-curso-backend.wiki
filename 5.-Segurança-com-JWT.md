Todos os endpoints consomem um Token JWT providenciado por um serviço de autenticação externo. O Spring Security é configurado para validar o token e aplicar restrições de acesso com base nos papéis (Roles).

### 1. Configuração de Segurança

```java
http
    .authorizeRequests()
        .requestMatchers(Paths.DEP_ADMIN_PATH.getPath() + "/**",
                         Paths.RES_ADMIN_PATH.getPath() + "/**").hasRole(Roles.ADMIN.getRole())
        .requestMatchers(Paths.DEP_MANAGER_PATH.getPath() + "/**",
                         Paths.RES_MANAGER_PATH.getPath() + "/**").hasAnyRole(Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole())
        .requestMatchers(Paths.RES_COMMONUSER_PATH.getPath() + "/**").hasAnyRole(Roles.RESPONSAVEL.getRole(), Roles.CUIDADOR.getRole(), Roles.ADMIN.getRole());
```

### 2. Paths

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

### 3. Roles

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

### 4. DTO de Retorno Padrão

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