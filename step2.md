Excellent 👏 Voici une version **développée, claire et structurée** de la section

### 🧩 **2. SOAP – théorie et pratique**

parfaite pour un **Jour 1 de formation** avec explications, schémas logiques et exemple concret en **Spring Boot**.

---

## 🧠 **A. Théorie**

### 🔹 Qu’est-ce que SOAP ?

**SOAP (Simple Object Access Protocol)** est un **protocole d’échange de messages** basé sur XML, conçu pour permettre la **communication entre applications** via des réseaux, indépendamment du langage ou de la plateforme.

Il est souvent utilisé dans des contextes :

* **d’intégration d’entreprise (EAI)**,
* **de systèmes critiques** (banque, santé, administration),
* **de conformité stricte** (transactions sécurisées, logs, etc.).

**SOAP ≠ REST**

* SOAP → protocole (basé sur un contrat XML).
* REST → style d’architecture (basé sur HTTP et des conventions).

---

## 🧩 **B. Structure d’un message SOAP**

Un message SOAP est un document XML structuré selon 4 parties principales :

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Header>
    <!-- Métadonnées : authentification, identifiant de session, etc. -->
  </soap:Header>
  <soap:Body>
    <m:getWeather xmlns:m="http://example.com/weather">
      <m:city>Paris</m:city>
    </m:getWeather>
  </soap:Body>
</soap:Envelope>
```

### 🔸 1. **Envelope**

* Élément racine, contient tout le message SOAP.
* Définit l’espace de nom XML SOAP.

### 🔸 2. **Header**

* Facultatif.
* Contient les informations de contexte (sécurité, transaction, traçabilité).

### 🔸 3. **Body**

* Partie principale du message.
* Contient la requête ou la réponse.

### 🔸 4. **Fault**

* Élément optionnel dans le `Body`, utilisé pour les erreurs.

```xml
<soap:Fault>
  <faultcode>SOAP-ENV:Client</faultcode>
  <faultstring>Ville non trouvée</faultstring>
</soap:Fault>
```

---

## 🧩 **C. WSDL (Web Service Description Language)**

Le **WSDL** est un document XML décrivant **le contrat du service SOAP** :

* les **opérations** disponibles,
* les **types de données** échangées,
* les **endpoints** (URLs),
* le **protocole** utilisé.

### Exemple simplifié :

```xml
<definitions name="WeatherService"
             targetNamespace="http://example.com/weather"
             xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
             xmlns:tns="http://example.com/weather"
             xmlns:xsd="http://www.w3.org/2001/XMLSchema">

  <message name="GetWeatherRequest">
    <part name="city" type="xsd:string"/>
  </message>

  <message name="GetWeatherResponse">
    <part name="temperature" type="xsd:int"/>
  </message>

  <portType name="WeatherPortType">
    <operation name="getWeather">
      <input message="tns:GetWeatherRequest"/>
      <output message="tns:GetWeatherResponse"/>
    </operation>
  </portType>

  <binding name="WeatherBinding" type="tns:WeatherPortType">
    <soap:binding transport="http://schemas.xmlsoap.org/soap/http"/>
  </binding>

  <service name="WeatherService">
    <port name="WeatherPort" binding="tns:WeatherBinding">
      <soap:address location="http://localhost:8080/ws"/>
    </port>
  </service>
</definitions>
```

➡️ En résumé, le **WSDL est au SOAP ce que le contrat OpenAPI est au REST**.

---

## 🧰 **D. Outils pour SOAP**

| Outil        | Description           | Usage principal                                        |
| ------------ | --------------------- | ------------------------------------------------------ |
| **SoapUI**   | Outil spécialisé SOAP | Création, test et validation de requêtes SOAP          |
| **Postman**  | Outil API généraliste | Envoi de requêtes SOAP (mode raw XML)                  |
| **wsimport** | Outil JDK             | Génération automatique du code client à partir du WSDL |

---

## ⚙️ **E. Exemple pratique : service SOAP avec Spring Boot**

### 🎯 Objectif :

Créer un **service météo** SOAP exposant une méthode `getWeather(city)`.

---

### 1️⃣ **Création du projet**

Créer un projet Spring Boot avec la dépendance :

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web-services</artifactId>
</dependency>
```

Structure :

```
src/main/java/com/example/weather
 ├── WeatherApplication.java
 ├── endpoint/
 │   └── WeatherEndpoint.java
 ├── service/
 │   └── WeatherService.java
 └── ws/
     └── weather.xsd
```

---

### 2️⃣ **Définition du contrat (XSD)**

Fichier : `src/main/resources/ws/weather.xsd`

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           targetNamespace="http://example.com/weather"
           elementFormDefault="qualified">

  <xs:element name="getWeatherRequest">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="city" type="xs:string"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>

  <xs:element name="getWeatherResponse">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="temperature" type="xs:int"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>

</xs:schema>
```

---

### 3️⃣ **Génération des classes Java à partir du XSD**

Ajouter le plugin Maven :

```xml
<plugin>
  <groupId>org.jvnet.jaxb2.maven2</groupId>
  <artifactId>maven-jaxb2-plugin</artifactId>
  <version>0.14.0</version>
  <executions>
    <execution>
      <goals><goal>generate</goal></goals>
    </execution>
  </executions>
  <configuration>
    <schemaDirectory>${project.basedir}/src/main/resources/ws</schemaDirectory>
  </configuration>
</plugin>
```

Puis :

```bash
mvn clean compile
```

---

### 4️⃣ **Création du service et endpoint**

#### `WeatherService.java`

```java
package com.example.weather.service;

import org.springframework.stereotype.Service;

@Service
public class WeatherService {
    public int getTemperature(String city) {
        return switch (city.toLowerCase()) {
            case "paris" -> 19;
            case "londres" -> 17;
            case "rome" -> 25;
            default -> 0;
        };
    }
}
```

#### `WeatherEndpoint.java`

```java
package com.example.weather.endpoint;

import com.example.weather.service.WeatherService;
import org.springframework.ws.server.endpoint.annotation.*;

@Endpoint
public class WeatherEndpoint {

    private static final String NAMESPACE_URI = "http://example.com/weather";
    private final WeatherService service;

    public WeatherEndpoint(WeatherService service) {
        this.service = service;
    }

    @PayloadRoot(namespace = NAMESPACE_URI, localPart = "getWeatherRequest")
    @ResponsePayload
    public GetWeatherResponse getWeather(@RequestPayload GetWeatherRequest request) {
        GetWeatherResponse response = new GetWeatherResponse();
        response.setTemperature(service.getTemperature(request.getCity()));
        return response;
    }
}
```

---

### 5️⃣ **Configuration du `MessageDispatcherServlet`**

```java
@Bean
public ServletRegistrationBean<MessageDispatcherServlet> messageDispatcherServlet(ApplicationContext context) {
    MessageDispatcherServlet servlet = new MessageDispatcherServlet();
    servlet.setApplicationContext(context);
    servlet.setTransformWsdlLocations(true);
    return new ServletRegistrationBean<>(servlet, "/ws/*");
}
```

Et exposer le WSDL :

```java
@Bean(name = "weather")
public DefaultWsdl11Definition defaultWsdl11Definition(XsdSchema schema) {
    DefaultWsdl11Definition def = new DefaultWsdl11Definition();
    def.setPortTypeName("WeatherPort");
    def.setLocationUri("/ws");
    def.setTargetNamespace("http://example.com/weather");
    def.setSchema(schema);
    return def;
}
```

---

### 6️⃣ **Test dans SoapUI**

**URL du WSDL :**

```
http://localhost:8080/ws/weather.wsdl
```

**Requête SOAP :**

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:wea="http://example.com/weather">
   <soapenv:Header/>
   <soapenv:Body>
      <wea:getWeatherRequest>
         <wea:city>Paris</wea:city>
      </wea:getWeatherRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

**Réponse :**

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <getWeatherResponse xmlns="http://example.com/weather">
      <temperature>19</temperature>
    </getWeatherResponse>
  </soap:Body>
</soap:Envelope>
```

---

### 7️⃣ **Client SOAP avec `wsimport`**

Générer un client Java depuis le WSDL :

```bash
wsimport -keep -p com.example.client http://localhost:8080/ws/weather.wsdl
```

---

Souhaites-tu que je te rédige **la section suivante du Jour 2 (REST – théorie et pratique)** dans le même style, avec code complet et explications ?
