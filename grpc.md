Excellent 👏
Voici la section **Jour 4 – Introduction à gRPC**, développée dans le même style que les précédentes : claire, progressive et accompagnée d’exemples concrets en **Java / Spring Boot**.

---

## ⚙️ **2. Introduction à gRPC**

---

### 🧩 **A. Pourquoi gRPC ?**

#### 🔹 1. Définition

**gRPC (Google Remote Procedure Call)** est un framework open source développé par Google, basé sur le protocole **HTTP/2** et le format **Protobuf (Protocol Buffers)**.

Il permet à deux applications de **communiquer efficacement**, même si elles sont écrites dans des langages différents (Java, Python, Go, C#, etc.), en appelant des **méthodes distantes** comme si elles étaient locales.

> 🧠 En résumé : gRPC = appels de fonctions entre applications distantes, ultra performants.

---

### 🔹 2. REST vs gRPC — Comparatif

| Critère                | **REST**                           | **gRPC**                                    |
| ---------------------- | ---------------------------------- | ------------------------------------------- |
| **Architecture**       | Basée sur ressources               | Basée sur RPC (appel de méthode)            |
| **Protocole**          | HTTP 1.1                           | HTTP/2                                      |
| **Format des données** | JSON                               | Protobuf (binaire)                          |
| **Performance**        | Moyenne (texte, plus lourd)        | Excellente (binaire, streaming)             |
| **Typage**             | Dynamique                          | Fortement typé (contrat `.proto`)           |
| **Streaming**          | Non (ou via WebSockets)            | Oui (unidirectionnel ou bidirectionnel)     |
| **Compatibilité**      | Universelle (navigateurs, mobiles) | Interne (microservices, backend)            |
| **Outils**             | Postman, Swagger                   | grpcurl, BloomRPC                           |
| **Cas d’usage idéal**  | API Web, intégration front         | Microservices internes, systèmes distribués |

**Illustration :**

```
REST :  /api/users/1  → GET → JSON
gRPC :  UserService.GetUser(UserRequest) → UserResponse
```

---

### 🔹 3. Pourquoi choisir gRPC ?

✅ **Performance** :

* Encodage binaire (Protobuf) → messages 5 à 10 fois plus légers que JSON.
* HTTP/2 → multiplexage (plusieurs requêtes sur une même connexion).

✅ **Contrat fort** :

* Le fichier `.proto` définit toutes les structures et services.
* Code généré automatiquement pour client et serveur.

✅ **Streaming natif** :

* Transmission continue de données (idéal pour monitoring, chat, streaming, etc.).

✅ **Multi-langage** :

* gRPC est interopérable (Java ↔ Python ↔ Go ↔ C++…).

---

## 🧩 **B. Format Protobuf et génération du code**

### 🔹 1. Qu’est-ce que Protobuf ?

**Protocol Buffers (Protobuf)** est un **format de sérialisation binaire** développé par Google.
C’est le “langage de description” des messages échangés dans gRPC.

**Avantages :**

* Compact et rapide.
* Typé et compatible multi-langages.
* Versionnable : les champs peuvent évoluer sans casser la compatibilité.

---

### 🔹 2. Exemple de fichier `.proto`

Fichier : `bank.proto`

```protobuf
syntax = "proto3";

package bank;

option java_multiple_files = true;
option java_package = "com.example.bank";
option java_outer_classname = "BankProto";

// Message d’entrée
message BalanceCheckRequest {
  int32 account_number = 1;
}

// Message de sortie
message AccountBalance {
  int32 account_number = 1;
  double balance = 2;
}

// Service gRPC
service BankService {
  rpc GetAccountBalance (BalanceCheckRequest) returns (AccountBalance);
}
```

---

### 🔹 3. Explication du `.proto`

| Élément              | Description                                     |
| -------------------- | ----------------------------------------------- |
| `syntax = "proto3";` | Version du langage Protobuf                     |
| `package bank;`      | Espace de nom du service                        |
| `message`            | Définit une structure de données échangée       |
| `service`            | Définit les méthodes RPC disponibles            |
| `rpc`                | Spécifie une méthode distante (entrée → sortie) |
| `option java_*`      | Génère des classes Java dans le bon package     |

---

### 🔹 4. Génération du code Java

Pour Spring Boot, on utilise le **plugin Maven gRPC + Protobuf** :

```xml
<plugin>
  <groupId>org.xolstice.maven.plugins</groupId>
  <artifactId>protobuf-maven-plugin</artifactId>
  <version>0.6.1</version>
  <configuration>
    <protocArtifact>com.google.protobuf:protoc:3.25.1:exe:${os.detected.classifier}</protocArtifact>
    <pluginId>grpc-java</pluginId>
    <pluginArtifact>io.grpc:protoc-gen-grpc-java:1.64.0:exe:${os.detected.classifier}</pluginArtifact>
  </configuration>
  <executions>
    <execution>
      <goals>
        <goal>compile</goal>
        <goal>compile-custom</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

Puis :

```bash
mvn clean compile
```

➡️ Cela génère automatiquement les classes Java :

```
BankServiceGrpc.java
BalanceCheckRequest.java
AccountBalance.java
```

---

## 🧩 **C. Service et Stub (client / serveur)**

gRPC fonctionne sur le modèle **serveur ↔ client**, où le client appelle une méthode distante définie dans le contrat `.proto`.

---

### 🔹 1. Côté serveur

#### Exemple : `BankServiceImpl.java`

```java
package com.example.bank.service;

import com.example.bank.*;
import io.grpc.stub.StreamObserver;
import net.devh.boot.grpc.server.service.GrpcService;

@GrpcService
public class BankServiceImpl extends BankServiceGrpc.BankServiceImplBase {

    @Override
    public void getAccountBalance(BalanceCheckRequest request,
                                  StreamObserver<AccountBalance> responseObserver) {

        int accountNumber = request.getAccountNumber();
        double balance = switch (accountNumber) {
            case 1 -> 500.0;
            case 2 -> 1000.0;
            default -> 0.0;
        };

        AccountBalance response = AccountBalance.newBuilder()
                .setAccountNumber(accountNumber)
                .setBalance(balance)
                .build();

        responseObserver.onNext(response);
        responseObserver.onCompleted();
    }
}
```

---

### 🔹 2. Côté client

#### Exemple : `BankClient.java`

```java
package com.example.bank.client;

import com.example.bank.*;
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

public class BankClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder
                .forAddress("localhost", 6565)
                .usePlaintext()
                .build();

        BankServiceGrpc.BankServiceBlockingStub stub =
                BankServiceGrpc.newBlockingStub(channel);

        BalanceCheckRequest request = BalanceCheckRequest.newBuilder()
                .setAccountNumber(1)
                .build();

        AccountBalance response = stub.getAccountBalance(request);
        System.out.println("Solde du compte : " + response.getBalance());

        channel.shutdown();
    }
}
```

**Sortie console :**

```
Solde du compte : 500.0
```

---

### 🔹 3. Types de communication gRPC

| Type                        | Description                             | Exemple             |
| --------------------------- | --------------------------------------- | ------------------- |
| **Unary**                   | 1 requête → 1 réponse                   | `GetAccountBalance` |
| **Server Streaming**        | 1 requête → plusieurs réponses          | `Withdraw(amount)`  |
| **Client Streaming**        | plusieurs requêtes → 1 réponse          | `Deposit(stream)`   |
| **Bidirectional Streaming** | plusieurs requêtes ↔ plusieurs réponses | Chat en temps réel  |

---

### 🔹 4. Test avec `grpcurl`

```
grpcurl -plaintext localhost:6565 list
grpcurl -plaintext -d '{"account_number":1}' localhost:6565 bank.BankService/GetAccountBalance
```

---

### 🔹 5. Avantages de Spring Boot gRPC Starter

Ajouter la dépendance :

```xml
<dependency>
  <groupId>net.devh</groupId>
  <artifactId>grpc-server-spring-boot-starter</artifactId>
  <version>3.0.0.RELEASE</version>
</dependency>

<dependency>
  <groupId>net.devh</groupId>
  <artifactId>grpc-client-spring-boot-starter</artifactId>
  <version>3.0.0.RELEASE</version>
</dependency>
```

Cela :

* Simplifie le démarrage du serveur (`@GrpcService`)
* Permet l’injection côté client (`@GrpcClient("bank-service")`)
* Gère automatiquement le transport HTTP/2

---

## 🧾 **Résumé visuel**

```
Client (Stub)  →  Appel RPC  →  Serveur (Service Impl)
      │                          │
      └──> Protobuf message ─────┘
```

**Fichier contrat** : `bank.proto`
**Génération automatique** : classes Java
**Communication** : HTTP/2 + Protobuf
**Résultat** : API performante, fortement typée, et rapide ⚡

---

Souhaites-tu que je continue avec la **suite du Jour 4 : “3. Exemple complet : BankService avec streaming (client/serveur)”**, pour montrer les 4 types de communication gRPC (unary, server streaming, client streaming, bidirectional) ?
