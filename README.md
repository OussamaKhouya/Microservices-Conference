# Activité Pratique N°4: Microservices Conference 

## 1. Contexte et objectif

Ce projet met en œuvre une architecture de microservices pour la gestion d’une conférence technique : intervenants (keynotes), sessions (conferences) et avis (reviews).  
L’ensemble est exposé via une interface Angular et sécurisé par Keycloak (OAuth2 / OpenID Connect).

---

## 2. Architecture

 `discovery-service` (Eureka Server) centralise l’enregistrement et la découverte des microservices.
- `gateway-service` (Spring Cloud Gateway) sert de point d’entrée unique et route les requêtes vers les services métiers.
- `keynote-service` gère le cycle de vie des intervenants (CRUD complet).
- `conference-service` gère les conférences, leurs inscriptions, leurs scores et les reviews, et consomme `keynote-service` via OpenFeign pour enrichir les données.
- `angular-front-app` fournit l’interface utilisateur pour administrer keynotes et conférences et consulter les avis.
- `Keycloak` assure l’authentification et l’autorisation des utilisateurs à l’aide de jetons JWT.

![architecture.png](architecture.png)

---

## 3. Microservices

### keynote-service

Gère les intervenants :

- `Keynote` : `id`, `lastName`, `firstName`, `email`, `functionTitle`
- DTOs : `KeynoteRequestDTO`, `KeynoteResponseDTO`
- `KeynoteRepository` : `JpaRepository<Keynote, Long>`
- API REST (`/api/keynotes`) avec un `KeynoteRestController` et un `KeynoteService` (CRUD complet)

Endpoints principaux :

- `GET /api/keynotes` — liste des keynotes
- `GET /api/keynotes/{id}` — détail d’un keynote
- `POST /api/keynotes` — ajouter
- `PUT /api/keynotes/{id}` — mettre à jour
- `DELETE /api/keynotes/{id}` — supprimer

Un `CommandLineRunner` peut être utilisé au démarrage pour insérer quelques keynotes de test.

---

### conference-service

Gère les conférences et les avis.

**Entités principales** :

- `Conference` :
    - `id`, `title`, `type` (`ACADEMIQUE` / `COMMERCIALE`),
    - `keynoteId`, `date`, `duration`, `numberOfRegistrations`, `score`
    - relation `OneToMany` avec `Review`
- `Review` :
    - `id`, `date`, `text`, `stars`, `conference`

**DTOs** :

- `ConferenceRequestDTO`, `ConferenceResponseDTO`
- `ReviewRequestDTO`, `ReviewResponseDTO`
- `KeynoteResponseDTO` (copie locale pour les infos keynote récupérées via Feign)

**Communication inter-service** (OpenFeign) :

```java
@FeignClient(name = "keynote-service")
public interface KeynoteRestClient {

    @GetMapping("/api/keynotes/{id}")
    KeynoteResponseDTO getKeynoteById(@PathVariable Long id);

    @GetMapping("/api/keynotes")
    List<KeynoteResponseDTO> getAllKeynotes();
}
```

---