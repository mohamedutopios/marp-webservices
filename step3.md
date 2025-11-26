Parfait 👍 Voici la partie **Jour 2 – REST : rappels et principes fondamentaux**, entièrement développée, claire et illustrée d’exemples concrets en **Spring Boot**.

---

## 🌐 **1. Rappels et principes REST**

---

### 🔹 **Qu’est-ce que REST ?**

**REST (Representational State Transfer)** est un **style d’architecture** pour concevoir des services web qui communiquent généralement via **HTTP**.

Il repose sur :

* des **ressources identifiables par des URI**,
* l’utilisation des **méthodes HTTP** standard,
* des **représentations** des données (souvent en JSON).

Un service REST n’est **pas un protocole**, mais un **ensemble de contraintes architecturales**.

---

## 🧱 **A. Ressources, URIs et verbes HTTP**

### 🔸 1. Ressources

Une **ressource** représente une entité manipulable dans le système :
exemples → `User`, `Product`, `Order`, `Book`, etc.

Chaque ressource doit être identifiée de manière unique par une **URI**.

**Exemples :**

| Ressource          | URI                    | Description          |
| ------------------ | ---------------------- | -------------------- |
| Tous les livres    | `/api/books`           | Collection de livres |
| Livre précis       | `/api/books/1`         | Livre dont l’ID = 1  |
| Auteurs d’un livre | `/api/books/1/authors` | Ressource liée       |

---

### 🔸 2. Verbes HTTP

Les **verbes HTTP** indiquent l’action à effectuer sur la ressource :

| Verbe      | Action                                          | Exemple               | Corps attendu | Réponse               |
| ---------- | ----------------------------------------------- | --------------------- | ------------- | --------------------- |
| **GET**    | Lire une ressource                              | `GET /api/books`      | ❌             | Liste de livres       |
| **GET**    | Lire une ressource spécifique                   | `GET /api/books/1`    | ❌             | Détails du livre      |
| **POST**   | Créer une ressource                             | `POST /api/books`     | ✅ (JSON)      | Livre créé            |
| **PUT**    | Mettre à jour une ressource existante (entière) | `PUT /api/books/1`    | ✅ (JSON)      | Livre mis à jour      |
| **PATCH**  | Mettre à jour partiellement                     | `PATCH /api/books/1`  | ✅ (JSON)      | Livre mis à jour      |
| **DELETE** | Supprimer une ressource                         | `DELETE /api/books/1` | ❌             | Statut de suppression |

**Bonnes pratiques :**

* URI = **nom** (ressource), pas **verbe**
  ✅ `/api/books`
  ❌ `/api/getBooks`
* REST est **centré sur les données**, non sur les actions.

---

### 🔸 3. Exemple pratique (Spring Boot)

```java
@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    // GET /api/books
    @GetMapping
    public List<Book> getAllBooks() {
        return service.findAll();
    }

    // GET /api/books/{id}
    @GetMapping("/{id}")
    public ResponseEntity<Book> getBook(@PathVariable Long id) {
        return service.findById(id)
                      .map(ResponseEntity::ok)
                      .orElse(ResponseEntity.notFound().build());
    }

    // POST /api/books
    @PostMapping
    public ResponseEntity<Book> createBook(@RequestBody Book book) {
        Book created = service.save(book);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    // PUT /api/books/{id}
    @PutMapping("/{id}")
    public ResponseEntity<Book> updateBook(@PathVariable Long id, @RequestBody Book updatedBook) {
        return service.update(id, updatedBook)
                      .map(ResponseEntity::ok)
                      .orElse(ResponseEntity.notFound().build());
    }

    // DELETE /api/books/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteBook(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## ⚙️ **B. Codes de statut HTTP**

Chaque réponse HTTP contient un **code de statut** indiquant le résultat de l’opération.

| Catégorie                | Code | Signification             | Exemple                             |
| ------------------------ | ---- | ------------------------- | ----------------------------------- |
| **2xx – Succès**         | 200  | OK (requête réussie)      | GET réussi                          |
|                          | 201  | Created (ressource créée) | POST réussi                         |
|                          | 204  | No Content                | DELETE réussi                       |
| **4xx – Erreur client**  | 400  | Bad Request               | Données invalides                   |
|                          | 401  | Unauthorized              | Authentification manquante          |
|                          | 403  | Forbidden                 | Accès refusé                        |
|                          | 404  | Not Found                 | Ressource inexistante               |
| **5xx – Erreur serveur** | 500  | Internal Server Error     | Exception serveur                   |
|                          | 503  | Service Unavailable       | Serveur temporairement indisponible |

---

### Exemple : retour JSON cohérent

```json
{
  "timestamp": "2025-11-06T09:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Book with ID 99 not found",
  "path": "/api/books/99"
}
```

**Astuce :**
👉 Utiliser un **`@ControllerAdvice`** global pour formater les erreurs de manière uniforme.

---

## ⚖️ **C. Idempotence et Statelessness**

### 🔸 1. Idempotence

Une **opération idempotente** est une action qui donne **le même résultat**, même si elle est **répétée plusieurs fois**.

| Méthode | Idempotente ? | Exemple                                      |
| ------- | ------------- | -------------------------------------------- |
| GET     | ✅ Oui         | Lire un livre plusieurs fois = même résultat |
| PUT     | ✅ Oui         | Met à jour la ressource avec le même contenu |
| DELETE  | ✅ Oui         | Supprimer deux fois = effet identique        |
| POST    | ❌ Non         | Crée une nouvelle ressource à chaque fois    |

**Exemple :**

```bash
# Requête PUT
PUT /api/books/1
{
  "title": "Kiffe kiffe demain",
  "author": "Faïza Guène"
}
```

➡️ Peu importe combien de fois tu la renvoies, le livre aura toujours les mêmes valeurs.

---

### 🔸 2. Statelessness

Un service REST est **sans état (stateless)** :

* le serveur **ne garde pas d’information de session** entre deux requêtes,
* chaque requête doit contenir **toutes les informations nécessaires** à son traitement.

**Conséquences :**
✅ Haute scalabilité (le serveur n’a rien à mémoriser)
⚠️ Nécessite de renvoyer le token d’authentification à chaque requête (ex. JWT).

**Exemple :**

```http
GET /api/books/1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Le serveur ne "sait pas" qui tu es sans ce token.

---

## 🧩 **Résumé visuel**

```
[Client] ⇄ [API REST] ⇄ [Base de données]

Ressource : /api/books/1
Méthode  : GET
Corps    : -
Réponse  : 200 OK + JSON
```

**Principes clés :**

* 🧱 Ressource identifiable via URI
* 🚦 Verbes HTTP respectés
* 💬 JSON comme format d’échange
* 🔁 Idempotence
* 🧠 Statelessness

---

Souhaites-tu que je continue avec la **section suivante du Jour 2 : "2. Mise en pratique avec Spring Boot (CRUD complet REST)"**, avec code Java, structure du projet, et exemples de requêtes `curl` / Postman ?
