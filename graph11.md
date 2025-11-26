Voici **une explication claire, détaillée et pédagogique** des **directives GraphQL**, en particulier `@include` et `@skip`.

Toujours sans images — comme tu le préfères.

---

# 🔥 Qu’est-ce qu’une directive GraphQL ?

Une **directive** est un mot-clé spécial qui permet de **modifier dynamiquement l’exécution** d’une requête GraphQL.

En clair :
👉 Ça ajoute de **la logique conditionnelle** directement dans la requête.
👉 Le server GraphQL décide *d’inclure ou d’ignorer* certains champs selon des variables.

Les directives s’écrivent avec `@`.

GraphQL standard propose **deux directives natives** :

* `@include(if: Boolean!)`
* `@skip(if: Boolean!)`

Ce sont les deux seules directives définies par la spécification officielle.

Tu peux aussi créer tes propres directives, mais ici on reste sur les directives natives.

---

# 🟦 1️⃣ Directive `@include(if: Boolean!)`

### 📌 Rôle

**Inclure un champ seulement si la condition `if` est vraie.**

### ✔ Exemple

```graphql
query GetUser($showEmail: Boolean!) {
  user(id: 1) {
    name
    email @include(if: $showEmail)
  }
}
```

### JSON envoyé :

```json
{
  "showEmail": true
}
```

➡ L’email apparaît.

```json
{
  "showEmail": false
}
```

➡ Le champ `email` est complètement *supprimé* de la réponse.

---

# 🟥 2️⃣ Directive `@skip(if: Boolean!)`

### 📌 Rôle

**Ignorer un champ si la condition est vraie.**

C’est l’inverse de `@include`.

### ✔ Exemple

```graphql
query GetUser($hideEmail: Boolean!) {
  user(id: 1) {
    name
    email @skip(if: $hideEmail)
  }
}
```

### JSON envoyé :

```json
{
  "hideEmail": true
}
```

➡ `email` n’apparaît pas.

```json
{
  "hideEmail": false
}
```

➡ `email` apparaît.

---

# 🔁 3️⃣ Comparaison simple : `@include` vs `@skip`

| Directive             | Comportement            |
| --------------------- | ----------------------- |
| `@include(if: true)`  | Le champ est **inclus** |
| `@include(if: false)` | Le champ est **ignoré** |
| `@skip(if: true)`     | Le champ est **ignoré** |
| `@skip(if: false)`    | Le champ est **inclus** |

Les deux se complètent parfaitement, mais généralement on utilise plutôt :

* `@include` pour *afficher* quelque chose conditionnellement
* `@skip` pour *cacher* quelque chose conditionnellement

---

# 🧪 4️⃣ Exemple pratique : pagination conditionnelle

```graphql
query Products($withReviews: Boolean!) {
  products {
    id
    name
    reviews @include(if: $withReviews) {
      rating
      comment
    }
  }
}
```

➡ Le client décide en variable s’il veut les reviews ou non.

---

# 🧬 5️⃣ Exemple pratique : débogage optionnel

```graphql
query UserWithDebug($debug: Boolean!) {
  user(id: 1) {
    name
    email
    debugInfo @include(if: $debug)
  }
}
```

Super utile pour cacher des champs “internes” selon le client.

---

# 📥 6️⃣ Exemple avec alias + directive

```graphql
query ($includePosts: Boolean!) {
  mainUser: user(id: 1) {
    name
    posts @include(if: $includePosts) {
      title
    }
  }
}
```

---

# 🧠 7️⃣ Limitations importantes

* Les directives **ne modifient PAS les resolvers** → elles ne font que *filter* la réponse *après exécution*.
* On ne peut pas mettre des conditions du type “affiche si id > 10”.
* Les directives natives ne fonctionnent que sur :

  * champs
  * fragments
* Elles ne gèrent pas la logique métier.

---

# 🏗️ 8️⃣ Directives personnalisées (bonus théorique)

GraphQL permet de définir tes propres directives comme :

```graphql
directive @auth(role: String!) on FIELD_DEFINITION
directive @deprecated(reason: String) on FIELD_DEFINITION
```

Mais ce n’est pas standard.
Les seules directives **officielles** sont `@skip` et `@include`.

---

# 📌 Résumé ultra-clair

| Directive               | Fonction                                |
| ----------------------- | --------------------------------------- |
| `@include(if: Boolean)` | **Inclure** le champ si condition vraie |
| `@skip(if: Boolean)`    | **Ignorer** le champ si condition vraie |

Ces directives rendent GraphQL **dynamique**, permettent de :

✔ éviter d’envoyer des données inutiles
✔ adapter la réponse selon le contexte
✔ simplifier la vie du frontend
✔ construire des queries “intelligentes”

---

Si tu veux maintenant :
👉 des exercices / TP pour pratiquer `@skip` et `@include`
👉 créer une **directive custom** dans Spring Boot
👉 ou un **schéma complet avec directives avancées**

Dis-moi !
