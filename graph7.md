Voici **une explication complète, détaillée et pédagogique** de ce qu’est une **requête GraphQL** (`query { }`), comment elle fonctionne, sa syntaxe, ses variantes, ses paramètres, ses alias, ses fragments, etc.

Sans images — comme tu préfères.

---

# 🔥 Qu’est-ce qu’une requête GraphQL ? (`query { }`)

Une **requête GraphQL** est la manière dont un **client demande des données** à un serveur GraphQL.

Elle ressemble à un objet JSON…
…mais ce n’est pas du JSON, ni du SQL, ni du JavaScript.

C’est un **langage de requête** spécifique (GQL).

### Structure minimale :

```graphql
query {
  champ
}
```

Le mot-clé `query` est **optionnel**.
Tu peux écrire :

```graphql
{
  champ
}
```

---

# 🎯 1. Une query = une "question" envoyée au serveur

Exemple simple :

```graphql
query {
  hello
}
```

Le serveur répond :

```json
{
  "data": {
    "hello": "Bonjour Mohamed !"
  }
}
```

➡ GraphQL renvoie **exactement** ce que tu demandes.
➡ Pas plus. Pas moins.

---

# 🧱 2. Query avec un type défini dans le schema

Si ton schéma a :

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

type Query {
  user(id: ID!): User
  users: [User!]!
}
```

Tu peux interroger :

### Un user par ID :

```graphql
query {
  user(id: 1) {
    id
    name
    email
  }
}
```

### La liste de tous les users :

```graphql
query {
  users {
    id
    name
  }
}
```

---

# 🎯 3. Le client choisit les champs qu’il veut

GraphQL **ne renvoie que les champs demandés**.

Exemple, tu demandes uniquement le nom :

```graphql
{
  user(id: 1) {
    name
  }
}
```

Réponse :

```json
{
  "data": {
    "user": {
      "name": "Mohamed"
    }
  }
}
```

Tu ne reçois *que ce que tu veux* → clé de la performance.

---

# 🧩 4. Query avec arguments

Les queries acceptent des paramètres (comme des fonctions).

```graphql
query {
  user(id: 42) {
    name
    email
  }
}
```

➡ Ici, `id` est un **argument**.

---

# 🔧 5. Query avec variables (meilleure pratique)

Au lieu de mettre l’ID en dur, on utilise des **variables** :

### 1️⃣ Déclaration de la query :

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
  }
}
```

### 2️⃣ Valeurs envoyées en JSON :

```json
{
  "id": 42
}
```

👉 Très utilisé dans les clients : React, Angular, apps mobiles…

---

# 🧾 6. Alias : renommer les champs dans la réponse

Utile pour appeler la même query plusieurs fois.

```graphql
{
  u1: user(id: 1) {
    name
  }
  u2: user(id: 2) {
    name
  }
}
```

Résultat :

```json
{
  "data": {
    "u1": { "name": "Mohamed" },
    "u2": { "name": "Fatima" }
  }
}
```

---

# 🧩 7. Fragments : réutiliser des morceaux de requête

Quand plusieurs objets partagent des champs communs :

```graphql
fragment UserFields on User {
  id
  name
  email
}

query {
  user(id: 1) {
    ...UserFields
  }
  users {
    ...UserFields
  }
}
```

➡ Réduit la duplication.

---

# 🔎 8. Inline fragments (pour les interfaces & unions)

Si une query peut renvoyer plusieurs types possibles :

```graphql
query {
  search(text: "mohamed") {
    ... on User {
      name
    }
    ... on Post {
      title
    }
  }
}
```

---

# 📌 9. Directives (`@include`, `@skip`)

Permettent d’ajouter de la logique conditionnelle.

Exemple :

```graphql
query GetUser($showEmail: Boolean!) {
  user(id: 1) {
    name
    email @include(if: $showEmail)
  }
}
```

JSON :

```json
{
  "showEmail": false
}
```

Résultat → email absent.

---

# 🔄 10. Une query peut traverser toutes les relations

GraphQL permet de naviguer dans les objets comme dans un arbre :

```graphql
query {
  user(id: 1) {
    name
    posts {
      title
      comments {
        text
        author {
          name
        }
      }
    }
  }
}
```

➡ Un seul appel = toutes les données.
➡ REST aurait nécessité **plusieurs URLs**.

---

# 💡 11. Le nom de l’opération (optionnel)

```graphql
query GetUserAndPosts {
  user(id: 5) {
    name
  }
}
```

Utile pour les logs, les erreurs et le caching.

---

# 📌 Résumé hyper clair

| Concept           | Rôle                            |
| ----------------- | ------------------------------- |
| `query { ... }`   | Demander des données            |
| `arguments`       | Fournir des paramètres          |
| `variables`       | Séparer la logique de la valeur |
| `alias`           | Renommer des champs             |
| `fragment`        | Réutiliser des blocs            |
| `inline fragment` | Gestion des types polymorphes   |
| `directives`      | Conditions & logique dynamique  |

---

# 🎯 L’idée la plus importante

👉 **Le client décide exactement ce qu’il veut**
👉 **Le serveur renvoie exactement ce qui est demandé**

Pas d’overfetching, pas d’underfetching.

---

Si tu veux, je peux te faire :

* une **collection complète d’exemples** (basique → avancé)
* un **TP pratique** pour apprendre à construire des queries
* ou te montrer **l’équivalent REST vs GraphQL** pour les mêmes données.

Dis-moi !
