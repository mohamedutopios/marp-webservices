Voici **une explication complète, simple et très précise** de la **notion de Subscriptions en GraphQL**, uniquement la partie théorique comme tu le demandes.
Aucune image — fidèle à ta préférence.

---

# 🔥 Qu’est-ce qu’une Subscription en GraphQL ?

Une **Subscription** est un type d’opération GraphQL qui permet au client de **recevoir des données en temps réel** depuis le serveur.

👉 Contrairement à `query` (lecture) et `mutation` (écriture),
👉 une `subscription` établit **une connexion permanente** entre client et serveur.

C’est l’équivalent de :

* WebSocket
* SSE (Server Sent Events)
* EventStream
* Pub/Sub

Mais intégré dans **l’écosystème GraphQL**, avec le même système de schéma et de typage.

---

# 🎯 Le rôle des Subscriptions

Les Subscriptions servent quand :

* une donnée change en temps réel
* plusieurs utilisateurs doivent voir une mise à jour
* un évènement doit être notifié immédiatement

Exemples classiques :

✔ Nouveau message dans un chat
✔ Statut d’une commande qui évolue (préparation → livraison → livré)
✔ Mise à jour d’un dashboard en live
✔ Notifications en direct
✔ Évènements provenant d’un autre service (Kafka, RabbitMQ…)

---

# 🧱 Comment fonctionne une Subscription (en théorie) ?

## 1. Le client envoie une requête GraphQL spéciale

Exemple :

```graphql
subscription {
  userCreated {
    id
    name
  }
}
```

Le client dit au serveur :

> “Préviens-moi chaque fois qu’un nouvel utilisateur est créé.”

## 2. Le serveur établit une connexion WebSocket

Les Subscriptions utilisent **WebSockets** (pas HTTP).

* La connexion reste ouverte
* Le serveur peut envoyer des messages à tout moment
* Il n’y a pas de polling (pas de rafraîchissement manuel)

## 3. Quand une mutation produit un évènement…

Exemple :

```graphql
mutation {
  createUser(input: {name: "Mohamed"}) {
    id
    name
  }
}
```

…le serveur “publie” l’évènement dans un **canal**.

## 4. La Subscription reçoit l’évènement

```json
{
  "data": {
    "userCreated": {
      "id": "42",
      "name": "Mohamed"
    }
  }
}
```

➡ Le client est mis à jour automatiquement.

---

# 🧩 Architecture logique d’une Subscription

Même en théorie, les Subscriptions suivent un modèle **pub/sub** :

* **Subscribe** → le client s'abonne à un évènement
* **Publish** → une mutation déclenche un évènement
* **Notify** → le serveur envoie l’évènement au client

C’est un pattern extrêmement utilisé dans les architectures modernes (Kafka, Redis PubSub, MQTT, etc.).

---

# 📐 Déclaration d’une Subscription dans un schéma GraphQL

Dans le schema SDL :

```graphql
type Subscription {
  userCreated: User!
  messageAdded(roomId: ID!): Message!
}
```

Deux points à établir :

1. ce à quoi le client s’abonne (`userCreated`)
2. ce que le serveur enverra à chaque notification (un `User`)

---

# 🔄 Le lien Mutation → Subscription (théorique)

Une Subscription est souvent “alimentée” par une Mutation.

Exemple :

```graphql
type Mutation {
  createUser(input: NewUserInput!): User!
}
```

Le flux complet :

**createUser** (mutation) → **publish(userCreated)**
**Subscription userCreated** → reçoit l’évènement

➡ Le serveur GraphQL fait comme une “jointure” entre mutation et subscription.

---

# 🧠 Important : Subscriptions ≠ Queries avec refresh

Les Subscriptions ne sont PAS :

* un long polling
* un rafraîchissement manuel
* un timer (setInterval)
* un appel REST répété

Les Subscriptions = **une connexion en direct**.

---

# ⚙️ Protocoles utilisés (théorique)

Les Subscriptions reposent sur :

### ✔ WebSocket

Le plus courant :

* persistant
* bidirectionnel
* faible latence

### ✔ Protocoles spécifiques GraphQL

Tu verras souvent :

* `graphql-ws`
* `subscriptions-transport-ws` (ancien)
* `graphql-transport-ws` (plus moderne)

Le choix dépend du framework (Apollo, Yoga, Mercurius, Spring GraphQL…).

---

# 🔒 Authentification des Subscriptions

Le client doit s’authentifier **au moment de l’ouverture du WebSocket**, car ensuite…
le serveur pousse directement les données !

Donc :

* JWT dans les headers
* Token dans le payload d’ouverture de socket

Quand la connexion est établie → l’utilisateur reste authentifié.

---

# 📌 Limites et points d’attention (théorique)

Les Subscriptions sont puissantes mais :

* demandent un serveur capable de gérer WebSocket
* nécessitent un système pub/sub backend (Redis, Kafka…)
* ne fonctionnent pas toujours bien derrière certains proxies
* nécessitent plus de ressources
* doivent être sécurisées (éviter d’envoyer des données sensibles)

Elles sont donc utilisées **seulement quand c’est nécessaire**.

---

# 🧪 Résumé ultra clair

| Concept        | Explication                                               |
| -------------- | --------------------------------------------------------- |
| Subscription   | Opération GraphQL pour recevoir des données en temps réel |
| Fonctionnement | WebSocket + Pub/Sub                                       |
| Déclencheur    | Souvent une mutation                                      |
| Usage          | Chat, notifications, dashboards live                      |
| Avantage       | Temps réel natif                                          |
| Inconvénient   | Complexité serveur, WebSocket, scaling                    |

---

# 🎯 Conclusion

Les **Subscriptions GraphQL** apportent une dimension *temps réel* à GraphQL :

✔ Une connexion WebSocket permanente
✔ Des mises à jour automatiques
✔ Parfait pour les applications interactives
✔ Intégré nativement au schéma GraphQL
✔ Modèle Pub/Sub simple et puissant

C’est la partie la plus avancée de GraphQL, mais aussi l'une des plus utiles pour des apps modernes.

---

Si tu veux maintenant :
👉 la **version pratique Spring Boot (avec WebSocket)**
👉 la **version Node.js avec Apollo Server**
👉 un **exemple complet Mutation + Subscription**
👉 un **TP Subscriptions pour tes apprenants**

Tu veux lequel ?
