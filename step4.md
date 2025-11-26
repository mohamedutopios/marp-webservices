Excellent 👏 Voici la section **Jour 2 – REST : Bonnes pratiques**, complète, claire et prête à être intégrée à ton support de formation (ou PDF).
Elle suit la continuité du cours sur REST, avec des exemples concrets en **Spring Boot** et des **bonnes pratiques industrielles**.

---

## ✅ **3. Bonnes pratiques REST**

Les bonnes pratiques permettent de rendre une API **prévisible**, **facile à consommer**, **évolutive**, et **maintenable**.
Elles concernent la **structure des URIs**, le **versioning**, la **pagination et les filtres**, ainsi que la **gestion centralisée des erreurs**.

---

## 🧩 **A. Structuration des URIs**

Une **URI** (Uniform Resource Identifier) doit être :

* simple,
* cohérente,
* compréhensible,
* et refléter la ressource, **pas l’action**.

### 🔹 1. Utiliser des **noms** et non des **verbes**

❌ Mauvais :

```
/api/getBooks
/api/createUser
```

✅ Bon :

```
/api/books
/api/users
```

---

### 🔹 2. Respecter la hiérarchie logique

Exemples :

| Action                           | URI                       | Méthode HTTP |
| -------------------------------- | ------------------------- | ------------ |
| Lister tous les livres           | `/api/books`              | GET          |
| Récupérer un livre               | `/api/books/{id}`         | GET          |
| Créer un livre                   | `/api/books`              | POST         |
| Mettre à jour un livre           | `/api/books/{id}`         | PUT          |
| Supprimer un livre               | `/api/books/{id}`         | DELETE       |
| Récupérer les auteurs d’un livre | `/api/books/{id}/authors` | GET          |

---

### 🔹 3. Utiliser le pluriel et le **snake_case** ou **kebab-case**

* REST privilégie les **ressources au pluriel** : `/api/books`, `/api/users`.
* Le **kebab-case** (tiret) est courant pour les URI :

  ```
  /api/books/1/reviews
  /api/book-categories
  ```

---

### 🔹 4. Utiliser les **sous-ressources** pour représenter des relations

Exemple :

```
GET /api/authors/1/books → liste des livres de l’auteur 1
```

---

## 🧩 **B. Versioning (`/api/v1`)**

Une API évolue avec le temps (ajout de champs, changement de modèle, suppression d’endpoints, etc.).
Le **versioning** évite de casser les anciens clients.

### 🔹 1. Version dans l’URI

✅ Méthode la plus utilisée :

```
/api/v1/books
/api/v2/books
```

**Avantage :**

* Simplicité et clarté.

---

### 🔹 2. Version dans les en-têtes HTTP (option avancée)

```
GET /api/books
Accept: application/vnd.company.app-v2+json
```

**Avantage :** séparation plus propre entre logique métier et versioning.
**Inconvénient :** moins visible et plus complexe à gérer.

---

### 🔹 3. Version dans le domaine (cas spécifique)

```
https://v2.api.monsite.com/books
```

Souvent utilisé dans des API publiques à grande échelle (Google, Stripe, etc.).

---

## 🧩 **C. Pagination, tri et filtres**

### 🔹 1. Pourquoi ?

Pour éviter de renvoyer **trop de données** d’un coup et permettre une **navigation efficace**.

---

### 🔹 2. Pagination

Convention la plus utilisée :

```
GET /api/books?page=2&size=10
```

**Réponse JSON :**

```json
{
  "content": [
    { "id": 11, "title": "Kiffe kiffe demain" },
    { "id": 12, "title": "L'Avare" }
  ],
  "page": 2,
  "size": 10,
  "totalElements": 45,
  "totalPages": 5
}
```

Exemple Spring Boot :

```java
@GetMapping
public Page<Book> getBooks(@RequestParam(defaultValue = "0") int page,
                           @RequestParam(defaultValue = "10") int size) {
    Pageable pageable = PageRequest.of(page, size);
    return bookRepository.findAll(pageable);
}
```

---

### 🔹 3. Tri et filtres

```
GET /api/books?sort=title,asc
GET /api/books?author=guene
GET /api/books?price_min=10&price_max=30
```

Exemple avec Spring Data JPA :

```java
@GetMapping
public List<Book> searchBooks(
    @RequestParam(required = false) String author,
    @RequestParam(required = false) Double price_min,
    @RequestParam(required = false) Double price_max) {
    
    return repository.findByCriteria(author, price_min, price_max);
}
```

---

## 🧩 **D. Gestion des erreurs (Exception Handler global)**

Une API REST doit :

* renvoyer des **codes de statut cohérents** (404, 400, 500, etc.),
* et un **format d’erreur uniforme**.

---

### 🔹 1. Exemple de réponse d’erreur

```json
{
  "timestamp": "2025-11-06T10:20:00",
  "status": 404,
  "error": "Not Found",
  "message": "Book with ID 99 not found",
  "path": "/api/books/99"
}
```

---

### 🔹 2. Exception globale avec `@ControllerAdvice`

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(EntityNotFoundException ex, WebRequest request) {
        Map<String, Object> body = new LinkedHashMap<>();
        body.put("timestamp", LocalDateTime.now());
        body.put("status", HttpStatus.NOT_FOUND.value());
        body.put("error", "Not Found");
        body.put("message", ex.getMessage());
        body.put("path", ((ServletWebRequest) request).getRequest().getRequestURI());
        return new ResponseEntity<>(body, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> handleAll(Exception ex, WebRequest request) {
        Map<String, Object> body = new LinkedHashMap<>();
        body.put("timestamp", LocalDateTime.now());
        body.put("status", HttpStatus.INTERNAL_SERVER_ERROR.value());
        body.put("error", "Internal Server Error");
        body.put("message", ex.getMessage());
        body.put("path", ((ServletWebRequest) request).getRequest().getRequestURI());
        return new ResponseEntity<>(body, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

---

### 🔹 3. Validation automatique des entrées

Utiliser `@Valid` et `@NotNull` sur les DTOs.

```java
public class BookDTO {
    @NotBlank
    private String title;

    @NotNull
    private Double price;
}
```

Si la validation échoue :

```json
{
  "status": 400,
  "errors": ["title must not be blank"]
}
```

---

## 🧩 **E. Résumé visuel**

```
📘 Structure des URI  → /api/books/1/authors
🏷️ Versioning         → /api/v1/books
📄 Pagination          → ?page=2&size=10
🔎 Filtres             → ?author=guene&sort=title,asc
⚠️ Gestion erreurs     → @ControllerAdvice + format JSON cohérent
```

---

Souhaites-tu que je poursuive avec **le Jour 3 : REST avancé, sécurité et documentation** (Swagger + Spring Security + JWT), dans le même style riche et structuré ?
