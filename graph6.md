Voici **une explication complète, très claire et pédagogique** de tous les éléments importants d’un **schéma GraphQL** :
👉 `type`,
👉 `Query`,
👉 `Mutation`,
👉 `Scalar`,
👉 `Enum`,
👉 `Input`.

C’est l’un des piliers fondamentaux de GraphQL, donc je t’explique tout **dans le détail**, sans images.

---

# 🔥 Le Schéma GraphQL (Schema Definition Language — SDL)

Le **schéma GraphQL** est écrit en **SDL (Schema Definition Language)** et décrit :

* les **types** exposés par l’API
* les **opérations** possibles (Query, Mutation, Subscription)
* les **valeurs scalaires**
* les **structures d’entrée**
* les **énumérations**
* les **relations entre objets**

C’est **le contrat** entre le client et le serveur.

---

# 🧱 1️⃣ `type` → Définition d’un objet

`type` sert à définir un **objet** avec des champs.

Exemple :

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
  active: Boolean!
}
```

### Explications :

* `User` est un objet du schéma.
* Chaque champ a :

  * un nom : `id`, `name`, `email`…
  * un type : `ID`, `String`, `Int`, `Boolean`
  * `!` signifie *non nul*.

### Types des champs :

| Nom du type | Description                         |
| ----------- | ----------------------------------- |
| `String`    | du texte                            |
| `Int`       | entier                              |
| `Float`     | nombre décimal                      |
| `Boolean`   | true/false                          |
| `ID`        | identifiant unique (souvent string) |

---

# 🔍 2️⃣ `Query` → Entrée principale pour *lire* des données

Chaque API GraphQL doit définir un type `Query`.

Exemple :

```graphql
type Query {
  users: [User!]!
  user(id: ID!): User
}
```

### Signification :

* `users` → retourne une liste d'utilisateurs
* `user(id: ID!)` → retourne un user qui correspond à l'ID

### Règle :

👉 **Toutes les requêtes GraphQL commencent obligatoirement dans `Query`**.

---

# ✏️ 3️⃣ `Mutation` → Modifier, créer, supprimer des données

`Mutation` permet de définir des opérations d’écriture :

* création
* mise à jour
* suppression

Exemple :

```graphql
type Mutation {
  createUser(input: NewUserInput!): User!
  deleteUser(id: ID!): Boolean!
}
```

### Interprétation :

* `createUser` crée un utilisateur et renvoie le `User` créé.
* `deleteUser` renvoie un `Boolean` (true si suppression réussie).

### Règle :

👉 Les opérations de mutation ressemblent à des fonctions.

---

# 🔢 4️⃣ `Scalar` → Types primitifs (ou scalaires)

Un **scalar** est une valeur primitive, non composée :

GraphQL propose **5 scalaires natifs** :

| Scalar    | Description                                |
| --------- | ------------------------------------------ |
| `Int`     | entier                                     |
| `Float`   | réel                                       |
| `String`  | texte                                      |
| `Boolean` | booléen                                    |
| `ID`      | identifiant unique (souvent string opaque) |

Tu peux créer **des scalars personnalisés** :

```graphql
scalar DateTime
```

Et ensuite l’utiliser dans un type :

```graphql
type Post {
  id: ID!
  title: String!
  publishedAt: DateTime!
}
```

Le resolver définira comment parser/formater ce scalar.

---

# 🎛️ 5️⃣ `Enum` → Ensemble de valeurs possibles

`Enum` permet d’imposer une liste de valeurs autorisées.

Exemple :

```graphql
enum Role {
  ADMIN
  USER
  GUEST
}
```

Usage :

```graphql
type User {
  id: ID!
  name: String!
  role: Role!
}
```

### Avantages :

* Pas d’erreur de typo
* Documentation automatique
* Typage strict
* Parfait pour les statuts, types, rôles, catégories…

---

# 📥 6️⃣ `Input` → Structure d’entrée pour les mutations

Les mutations ont souvent besoin de champs complexes (objets).
On utilise donc `input`.

Exemple :

```graphql
input NewUserInput {
  name: String!
  email: String!
  age: Int
}
```

Utilisation dans une mutation :

```graphql
type Mutation {
  createUser(input: NewUserInput!): User!
}
```

### Pourquoi utiliser `input` ?

* Sépare clairement les données d’entrée des types de sortie
* Évite les ambiguïtés
* Permet de valider les champs structurés

### Règle :

👉 Un type `input` ne peut contenir que des scalars, `enum`, ou d'autres `input`, mais **pas des types "object"**.

---

# 🔗 Bonus : Relations dans les types

GraphQL gère naturellement les relations :

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  author: User!
}
```

Grâce à ça, GraphQL peut faire des "jointures" dans une seule requête.

---

# 📌 Résumé ultra clair

| Élément    | Rôle                                          |
| ---------- | --------------------------------------------- |
| `type`     | Définition d’un objet (User, Post, Product…)  |
| `Query`    | Opérations de lecture                         |
| `Mutation` | Opérations d’écriture                         |
| `Scalar`   | Valeur primitive                              |
| `Enum`     | Valeur parmi un ensemble fini                 |
| `Input`    | Structure pour envoyer des données (mutation) |

---

# 🎯 Conclusion

Un schéma GraphQL bien construit doit :

* définir les objets (`type`)
* exposer les opérations du système (`Query`, `Mutation`)
* valider les valeurs (`Scalar`, `Enum`)
* structurer les entrées (`Input`)
* exprimer les relations entre objets

C’est **la pierre angulaire** d’une API GraphQL propre, simple, extensible et documentée automatiquement.

---

Si tu veux, je peux te faire maintenant :

👉 **Un schéma complet réaliste (Users, Posts, Comments, Auth)**
👉 **Un TP pour tes apprenants sur la construction d’un schema**
👉 **La version Spring Boot : fichiers `.graphqls` + resolvers + services**

Dis-moi ce que tu veux !
