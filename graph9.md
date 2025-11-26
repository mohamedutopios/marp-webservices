Voici **l’explication la plus complète et pédagogique** possible sur les **mutations GraphQL** — ce qu’elles sont, comment elles fonctionnent, leur syntaxe, leurs paramètres, leurs inputs, leurs retours, leurs bonnes pratiques, etc.

Sans images — comme tu le préfères.

---

# 🔥 Qu’est-ce qu’une mutation GraphQL ? (`mutation { }`)

En GraphQL :

* **Query = lecture (GET)**
* **Mutation = écriture (POST/PUT/PATCH/DELETE)**

Une mutation sert donc à :

✔ créer
✔ modifier
✔ supprimer

…des données.

Syntaxe minimale :

```graphql
mutation {
  createUser(name: "Mohamed") {
    id
    name
  }
}
```

---

# 🧱 1. Syntaxe d’une mutation

Une mutation s’écrit :

```graphql
mutation {
  nom_de_la_mutation(argument1: valeur1, argument2: valeur2) {
    champs_retorunés
  }
}
```

### Exemple simple :

```graphql
mutation {
  addProduct(name: "Laptop", price: 1299) {
    id
    name
    price
  }
}
```

---

# 🎯 2. Mutations = fonctions qui modifient le système

Dans ton schéma GraphQL :

```graphql
type Mutation {
  createUser(name: String!): User!
  deleteUser(id: ID!): Boolean!
}
```

Tu as déclaré deux opérations d'écriture :

* `createUser`
* `deleteUser`

Le serveur expose ensuite cette interface pour permettre au client de modifier les données.

---

# 🛠 3. Mutations avec variables (la vraie bonne pratique)

Le client ne doit PAS envoyer les arguments en dur.
On utilise des **variables** :

### 1️⃣ La mutation :

```graphql
mutation CreateUser($name: String!, $email: String!) {
  createUser(name: $name, email: $email) {
    id
    name
    email
  }
}
```

### 2️⃣ Les valeurs JSON envoyées au serveur :

```json
{
  "name": "Mohamed",
  "email": "mohamed@example.com"
}
```

### Avantages :

✔ plus propre
✔ plus sécurisé
✔ évite l’injection
✔ compatible front-end (React, Angular…)
✔ réutilisable

---

# 📥 4. Mutations avec `input` (moderne et indispensable)

Quand il y a beaucoup d’arguments, on utilise un type `input`.

### Déclaration dans le schéma :

```graphql
input NewUserInput {
  name: String!
  email: String!
  age: Int
}
```

### Mutation dans le schéma :

```graphql
type Mutation {
  createUser(input: NewUserInput!): User!
}
```

### Appel :

```graphql
mutation {
  createUser(input: {
    name: "Mohamed"
    email: "m@m.com"
    age: 30
  }) {
    id
    name
    email
  }
}
```

➡ Beaucoup plus lisible.
➡ Beaucoup plus maintenable.

---

# 🧪 5. Mutations avec retour d’objet (recommandé)

Une mutation retourne **toujours une donnée structurée**, jamais un simple "OK".

Exemple recommandé :

```graphql
mutation {
  createArticle(input: {...}) {
    id
    title
    createdAt
  }
}
```

➡ Le front sait IMMEDIATEMENT ce qui a été créé.

Exemple à éviter :

```graphql
mutation {
  createArticle(input: {...})
}
```

➡ Mauvaise pratique : pas d’info utile.

---

# ❌ 6. Mutations idempotentes ? Non.

Contrairement aux requêtes REST :

* `GET` = idempotent
* `PUT` = idempotent
* `POST` = non-idempotent
* `DELETE` = parfois idempotent

En GraphQL :

👉 **toutes les mutations sont considérées non-idempotentes**
car elles modifient le système.

Même si en interne, une mutation peut être idempotente, elle **ne doit pas être traitée comme telle** par les caches.

---

# 🧩 7. Exemple complet Mutation + Resolver (pseudo-code)

### Schéma :

```graphql
type Mutation {
  createUser(input: NewUserInput!): User!
}
```

### Resolver (pseudo-code Node.js) :

```js
Mutation: {
  createUser: (_, { input }, { dataSources }) => {
    return dataSources.userAPI.create(input);
  }
}
```

### Résultats possibles :

```json
{
  "data": {
    "createUser": {
      "id": "42",
      "name": "Mohamed",
      "email": "m@m.com"
    }
  }
}
```

---

# 🧠 8. Mutations dans des systèmes réels

GraphQL sert souvent pour :

### ✔ Création de ressources :

```graphql
createUser
createOrder
createPost
```

### ✔ Mise à jour :

```graphql
updateUser
updatePassword
updateProfile
```

### ✔ Suppression :

```graphql
deleteUser
deleteComment
```

### ✔ Actions métier :

```graphql
login
uploadFile
publishPost
checkout
like
subscribe
```

➡ Beaucoup plus expressif que REST.

---

# 🔌 9. Mutations & Subscriptions

Chaque fois qu’une mutation modifie les données, tu peux déclencher une **subscription**:

* `createUser` → `userCreated`
* `deleteComment` → `commentDeleted`

GraphQL devient un moteur temps réel complet.

---

# 📌 Résumé ultra clair

| Élément                      | Explication                                     |
| ---------------------------- | ----------------------------------------------- |
| `mutation {}`                | Permet de modifier les données                  |
| Arguments                    | passés directement ou via variables             |
| Input                        | structure d'entrée pour les mutations complexes |
| Retour                       | toujours un objet (pas juste “OK”)              |
| Non-idempotent               | chaque mutation modifie le système              |
| Connexion avec subscriptions | notifications en temps réel                     |

---

# 🎯 Conclusion

Les **mutations** rendent GraphQL aussi puissant en écriture qu’en lecture :

✔ ultra flexibles
✔ typées
✔ documentées automatiquement
✔ capables d’exprimer de vraies actions métier
✔ plus expressives que les méthodes REST classiques

---

Si tu veux maintenant :
👉 **les mutations dans Spring Boot (avec code complet)**
👉 ou un **TP complet sur les mutations**
👉 ou **un exemple d’API user complète : Query + Mutation + Resolver + Input**

Dis-moi !
