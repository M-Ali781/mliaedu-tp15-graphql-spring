# TP 15 : Service GraphQL avec Spring Boot

Le service gère des comptes bancaires avec Spring GraphQL, JPA et H2 en développement. Le schéma se trouve dans `src/main/resources/graphql`.

## Exécution

```powershell
mvn -B test
mvn spring-boot:run
```

Ouvrir http://localhost:8082/graphiql ou envoyer une requête à `/graphql`.

```graphql
mutation {
  saveCompte(compte: {solde: 2000, dateCreation: "2027-01-10", type: EPARGNE}) { id solde type }
}
query { allComptes { id solde type } }
```

Exécuter une seule opération à la fois dans GraphiQL. Docker Compose est disponible avec `docker compose up --build`.

## Captures des commandes

### 01 maven tests

![Sortie de commande locale](screenshots/01-maven-tests.png)

### 02 health

![Sortie de commande locale](screenshots/02-health.png)

### 03 graphql query

![Sortie de commande locale](screenshots/03-graphql-query.png)

Les images sont des rendus de sorties de commandes exécutées sur cette machine. Les commandes Docker et Kubernetes nécessitent leurs moteurs respectifs.

Les captures des API utilisent des ports locaux alternatifs pour éviter les collisions avec les services déjà lancés. Les commandes de démarrage ci-dessus utilisent les ports par défaut.
