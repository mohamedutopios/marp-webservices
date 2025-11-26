Voici **un programme de formation complet sur 1 journée**, parfaitement structuré, pédagogique, progressif et orienté pratique, pour apprendre GraphQL **de zéro à opérationnel**.

Aucune image — comme tu le préfères.

---

# 📅 **Programme de formation GraphQL – 1 journée (7h)**

## 🎯 **Objectifs pédagogiques**

À la fin de la journée, les apprenants seront capables de :

* Comprendre les concepts fondamentaux de GraphQL (schema, queries, mutations, resolvers).
* Comparer GraphQL et REST pour savoir quand utiliser l’un ou l’autre.
* Mettre en place une API GraphQL simple (Node ou Spring selon ton contexte).
* Créer leurs propres queries, mutations et types.
* Tester une API GraphQL avec GraphiQL / GraphQL Playground.
* Gérer les relations entre types, les erreurs et les bonnes pratiques.

---

# 🕘 **09h00 – 09h30 : Introduction & Concepts fondamentaux**

### Contenu :

* Pourquoi GraphQL ? Les limites de REST.
* Problèmes d’overfetching et underfetching.
* Le rôle de Facebook dans la création de GraphQL.
* Architecture d’un serveur GraphQL moderne.
* Le triptyque : **Schema – Query – Resolver**.

### Exercice :

* Analyse de requêtes REST classiques → identifier les problèmes résolus par GraphQL.

---

# 🕤 **09h30 – 10h30 : Le langage GraphQL**

### Contenu :

* Le schéma : `type`, `Query`, `Mutation`, `Scalar`, `Enum`, `Input`.
* Requêtes GraphQL : `query { }`
* Paramètres, alias, fragments.
* Mutations : `mutation { }`
* Notion de Subscriptions (théorique).
* Directives (`@include`, `@skip`).

### Exercice pratique :

* Écrire des queries simples en utilisant un API Playground.
* Exemples :

  ```graphql
  query {
    books {
      title
      author
    }
  }
  ```

---

# 🕙 **10h30 – 10h45 : Pause**

---

# 🕥 **10h45 – 12h00 : Construire une API GraphQL – Partie 1**

*(Tu pourras choisir : Node.js ou Spring Boot. Je peux te générer les deux variantes.)*

### Contenu :

* Structure d’un projet GraphQL.
* Installation des dépendances.

  * Node.js : Apollo Server / Yoga / Mercurius
  * Spring Boot : Spring for GraphQL
* Création du schéma :

  ```
  type Book {
    id: ID!
    title: String!
    author: String!
  }
  type Query {
    books: [Book!]
  }
  ```
* Création des resolvers.
* Serveur GraphQL : `/graphql`.

### Exercice pratique :

* Construire la première query : `books`.

---

# 🍽️ **12h00 – 13h00 : Pause déjeuner**

---

# 🕐 **13h00 – 14h00 : Construire une API GraphQL – Partie 2**

### Contenu :

* Ajouter des relations entre types :

  * 1-n (Author → Books)
  * n-1
* Résolveurs imbriqués.
* Inputs et Mutations :

  ```graphql
  input NewBookInput {
    title: String!
    author: String!
  }

  mutation {
    addBook(input: {title: "GraphQL", author: "Mohamed"}) {
      id
      title
    }
  }
  ```

### Exercice pratique :

* Ajouter une mutation `addBook`.
* Mettre en place un type relationnel Author–Book.

---

# 🕑 **14h00 – 15h00 : Avancés – Pagination, filtres, validation**

### Contenu :

* Filtrage par arguments :

  ```graphql
  query {
    books(author: "John") { id title }
  }
  ```
* Pagination :

  * Offset/limit
  * Cursor-based (théorique)
* Gestion des erreurs (GraphQL error vs. business error)
* Sécurité :

  * Limiter la profondeur (depth limiting)
  * Complexity limiting
  * Authentification et tokens (concepts)
* Meilleures pratiques de structure.

### Exercice :

* Ajouter un filtre simple dans la query `books(author: String)`.

---

# 🕒 **15h00 – 16h00 : Documentation, outils & introspection**

### Contenu :

* Introspection GraphQL : récupérer le schema.
* Documentation automatique.
* Utilisation de GraphiQL / Apollo Studio.
* Observabilité des requêtes GraphQL.
* Federation (théorique) :

  * Apollo Federation
  * Schema Stitching

### Exercice :

* Utiliser GraphQL Playground pour :

  * Consulter le schema
  * Tester des queries
  * Comprendre le tab "Docs"

---

# 🕓 **16h00 – 17h00 : Atelier final – Construire une vraie mini-API**

### Objectif :

Créer une API complète **Books & Authors** avec :

* Queries
* Mutations
* Relations
* Filtrage
* Documentation

### Activité guidée :

1. Créer les types `Book` et `Author`.
2. Créer les résolveurs :

   * `books`, `authors`, `book(id:)`, `author(id:)`
3. Ajouter une mutation `addAuthor`.
4. Ajouter une mutation `addBook(authorId)`.

### Livrable :

Une API GraphQL fonctionnelle avec :

* 1 endpoint
* 2 types
* Relations
* Query + Mutation complètes

---

# 🎁 **Bonus (si temps)**

* Subscriptions en temps réel (expliquer, montrer un exemple).
* Comment migrer une API REST → GraphQL.
* Comparer Apollo vs Yoga vs Mercurius vs Spring for GraphQL.

---

# 📘 **Supports fournis (si tu veux)**

Je peux te préparer :

* Le **PDF complet** du programme.
* Un **TP pas à pas**.
* Deux versions de code :

  * **GraphQL Node.js**
  * **GraphQL Spring Boot**
* Un **corrigé complet** des ateliers.

---

## Tu veux :

👉 que je te génère **les supports TP** ?
👉 une version **Node** ou **Spring Boot** pour la pratique ?
👉 un **repository GitHub complet** prêt à lancer ?
