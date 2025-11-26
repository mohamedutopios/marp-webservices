Parfait, je te fais une **explication complète, claire et pédagogique** des trois concepts fondamentaux des requêtes GraphQL :

👉 **Paramètres (arguments)**
👉 **Alias**
👉 **Fragments**

Ce sont des outils essentiels pour écrire des requêtes puissantes, propres et réutilisables.

Sans images, comme tu préfères.

---

# 🔥 1. Paramètres (Arguments)

Les **paramètres** servent à passer des valeurs à une query, une mutation ou un champ… exactement comme des arguments dans une fonction.

Deux façons principales de passer des paramètres :

---

## 🟦 1️⃣ Paramètres en ligne (hardcodés)

Exemple :

```graphql
query {
  user(id: 5) {
    name
    email
  }
}
```

Ici :

* `id` est un **paramètre**
* `5` est la **valeur**

Les paramètres peuvent être :

* scalaires (`String`, `Int`, `Boolean`, `ID`, etc.)
* enum
* objets input

---

## 🟩 2️⃣ Paramètres avec **variables** (bonne pratique)

Au lieu d’inscrire la valeur "en dur", tu déclares une variable :

### Déclaration de la query + variables

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    name
    email
  }
}
```

### JSON envoyé au serveur :

```json
{
  "id": 5
}
```

### Avantages :

✔ plus propre
✔ plus sécurisé
✔ évite l’injection
✔ compatible avec les frontends (React, Angular, etc.)

---

## 📝 Variables multiples

```graphql
query Search($name: String, $limit: Int!) {
  users(name: $name, limit: $limit) {
    id
    name
  }
}
```

JSON :

```json
{
  "name": "Mohamed",
  "limit": 10
}
```

---

# 🎨 2. Alias

Les **alias** permettent :

1. de renommer un champ dans la réponse
2. d’appeler plusieurs fois la même query avec des paramètres différents

Syntaxe :

```
nouveauNom: champ
```

---

## 🟦 1️⃣ Exemple : renommer un champ

```graphql
{
  user1: user(id: 1) {
    name
  }
}
```

Réponse :

```json
{
  "data": {
    "user1": {
      "name": "Mohamed"
    }
  }
}
```

---

## 🟩 2️⃣ Exemple : appeler deux fois la même query

```graphql
{
  firstUser: user(id: 1) {
    name
  }
  secondUser: user(id: 2) {
    name
  }
}
```

➡ En REST, il aurait fallu 2 appels.
➡ En GraphQL, 1 seule requête.

---

## 🟨 3️⃣ Cas d’usage : personnaliser la structure

```graphql
{
  profile: user(id: 1) {
    name
  }
  adminPanel: user(id: 1) {
    email
  }
}
```

---

# 🧩 3. Fragments

Les **fragments** servent à réutiliser un groupe de champs dans plusieurs endroits d’une requête.

Sans fragments, tu dupliques :

```graphql
{
  user(id: 1) {
    id
    name
    email
  }
  users {
    id
    name
    email
  }
}
```

Avec fragment :

---

## 🟦 1️⃣ Déclaration d’un fragment

```graphql
fragment UserFields on User {
  id
  name
  email
}
```

---

## 🟩 2️⃣ Utilisation du fragment

```graphql
{
  user(id: 1) {
    ...UserFields
  }
  users {
    ...UserFields
  }
}
```

Résultat → exactement les mêmes données.

---

# 🌐 4. Inline fragments (bonus)

Utilisés quand un champ peut retourner **plusieurs types possibles** (interfaces, unions).

Exemple :

```graphql
{
  search(text: "car") {
    ... on User {
      name
    }
    ... on Product {
      title
      price
    }
  }
}
```

---

# 📌 Résumé ultra clair

| Concept              | Rôle                                                      |
| -------------------- | --------------------------------------------------------- |
| **Paramètres**       | Passer des valeurs à une query ou mutation                |
| **Variables**        | Mieux gérer ces paramètres (séparation code/valeurs)      |
| **Alias**            | Renommer un champ ou appeler plusieurs fois la même query |
| **Fragments**        | Réutiliser un groupe de champs (évite les répétitions)    |
| **Inline fragments** | Gérer les types polymorphes (union / interface)           |

---

# 🎯 Pourquoi ces outils sont indispensables ?

✔ Ils rendent les queries **plus puissantes**
✔ Ils rendent le code **plus propre et maintenable**
✔ Ils évitent la duplication
✔ Ils permettent de composer des requêtes complexes
✔ Ils optimisent les échanges avec le serveur

---

Si tu veux maintenant :

👉 **des exercices pratiques** (à faire en cours)
👉 un **TP complet** avec paramètres, alias, fragments
👉 un tableau comparatif **Query vs REST**

Dis-moi.
