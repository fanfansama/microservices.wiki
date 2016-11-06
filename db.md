# Quelques Features Avancées
_voir la branche M2_db_

Pour accéder à vos données, Spring boot ne vous laissera pas en reste (http://docs.spring.io/spring-boot/docs/current/reference/html/howto-data-access.html).

## Accés aux données

Commencer par ajouter le driver de votre base préféré, ajouter la dépendance de spring-boot-starter-data-jpa et codez !

## Migration des données au démarrage

Pour automatiquement, lancer les migrations de base de données de [Flyway](https://flywaydb.org/), ajouter *org.flywaydb:flyway-core* à votre pom.xml. Et fonctionne aussi bien avec liquibase en ajoutant *org.liquibase:liquibase-core*

## HATEOAS

Les ressources REST, les codes et les verbes HTTP (GET, POST, PUT, DELETE) n'ont plus de mystère pour vous ? Alors il est temps de passer à l'étape supérieure, le HATEOAS (abbreviation pour *Hypermedia As The Engine Of Application State*).
 
![martinfowler](http://martinfowler.com/articles/images/richardsonMaturityModel/overview.png)
_Le modèle de maturité de Richardson mis en image par Martin Fowler_

Hateoas introduit la possibilité de découvrir l'API, la permettant d'être auto-documentée.
```json
{
    "content": [ {
        "price": 499.00,
        "description": "Apple tablet device",
        "name": "iPad",
        "links": [ {
            "rel": "self",
            "href": "http://localhost:8080/product/1"
        } ],
        "attributes": {
            "connector": "socket"
        }
    }, {
        "price": 49.00,
        "description": "Dock for iPhone/iPad",
        "name": "Dock",
        "links": [ {
            "rel": "self",
            "href": "http://localhost:8080/product/3"
        } ],
        "attributes": {
            "connector": "plug"
        }
    } ],
    "links": [ {
        "rel": "product.search",
        "href": "http://localhost:8080/product/search"
    } ]
} 
```

Convaincu par l'HATEOAS ? Alors suivez le [guide](https://spring.io/guides/gs/rest-hateoas/)
 