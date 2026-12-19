# Architecture microservices avec Spring Boot

Ce projet permet de mettre en place une petite application basée sur une
architecture microservices. Les services sont développés avec Spring
Boot et Spring Cloud. Docker est utilisé pour les exécuter séparément,
tandis que GitHub Actions automatise la compilation et les tests.
Prometheus et Grafana servent à suivre l'état des services et leurs
métriques.

L'application contient quatre services principaux : Eureka, la
calculatrice, le service de statistiques et la passerelle Gateway. Les
résultats des calculs sont enregistrés dans une base MySQL.

## Sommaire

1.  [Objectifs du projet](#1-objectifs-du-projet)
2.  [Architecture](#2-architecture)
3.  [Outils nécessaires](#3-outils-nécessaires)
4.  [Organisation des fichiers](#4-organisation-des-fichiers)
5.  [Démarrer l'application](#5-démarrer-lapplication)
6.  [Faire quelques tests](#6-faire-quelques-tests)
7.  [Utilisation de Docker](#7-utilisation-de-docker)
8.  [Pipeline GitHub Actions](#8-pipeline-github-actions)
9.  [Monitoring](#9-monitoring)
10. [Erreurs rencontrées](#10-erreurs-rencontrées)
11. [Informations sur le projet](#11-informations-sur-le-projet)

------------------------------------------------------------------------

## 1. Objectifs du projet

Le but est de séparer les différentes fonctionnalités de l'application
dans plusieurs services, au lieu de tout regrouper dans une seule
application.

Pendant la mise en place, on utilise :

-   **Spring Boot** pour développer les services Java ;
-   **Eureka** pour permettre aux services de se déclarer et de se
    retrouver ;
-   **Spring Cloud Gateway** pour recevoir les requêtes et les rediriger
    ;
-   **Maven** pour compiler les projets et générer les fichiers JAR ;
-   **Docker et Docker Compose** pour créer et démarrer les conteneurs ;
-   **GitHub Actions** pour automatiser le build, les tests et la
    publication des images ;
-   **Prometheus et Grafana** pour récupérer et afficher les métriques.

## 2. Architecture

Le client passe d'abord par Gateway. Selon l'URL demandée, Gateway
transmet la requête au service de calcul ou au service statistique.
Eureka garde les informations des services enregistrés. De son côté, le
service de calcul utilise MySQL pour conserver les résultats.

Prometheus récupère les métriques exposées par les applications. Grafana
utilise ensuite ces données pour afficher les informations dans des
tableaux de bord.

``` mermaid
flowchart LR
    client([Client]) --> gateway[Gateway-Service :8181]
    gateway --> calc[Caculatrice-Service :8084]
    gateway --> stats[CalculStatistique-Service :8083]
    calc --> mysql[(MySQL :3306)]
    gateway -. enregistrement .-> eureka[Eureka-Service :8761]
    calc -. enregistrement .-> eureka
    stats -. enregistrement .-> eureka
    prom[Prometheus :9090] -- scrape /actuator/prometheus --> gateway
    prom --> calc
    prom --> stats
    prom --> eureka
    graf[Grafana :3000] --> prom
```

### Les services et leurs ports

Eureka-Service : Port : 8761 — Rôle : Serveur de découverte de services.

Caculatrice-Service : Port : 8084 — Rôle : Opérations de calcul, résultats stockés dans MySQL (calculdb1).

CalculStatistique-Service : Port : 8083 — Rôle : Calculs statistiques (moyenne).

Gateway-Service : Port : 8181 — Rôle : Point d'entrée unique, routage via Eureka.

MySQL : Port : 3307 (hôte) → 3306 — Rôle : Base de données calculdb1.

Prometheus : Port : 9090 — Rôle : Collecte des métriques.

Grafana : Port : 3000 — Rôle : Tableaux de bord.
## 3. Outils nécessaires

Pour travailler sur le projet, il faut avoir installé :

-   Java JDK 17 ou une version plus récente ;
-   Maven 3.9 ou supérieur (le wrapper `mvnw.cmd` peut aussi être
    utilisé) ;
-   Git ;
-   Docker avec Docker Compose ;
-   un compte GitHub ;
-   un compte Docker Hub pour la publication des images.

## 4. Organisation des fichiers

Voici les principaux dossiers et fichiers du dépôt :

``` text
.
├── .github/
│   └── workflows/
│       └── ci.yaml
├── docker-compose.yaml
├── monitoring/
│   ├── prometheus.yml
│   └── grafana/
│       └── provisioning/
│           └── datasources/
│               └── datasource.yml
├── Eureka-Service/
├── Caculatrice-Service/
├── CalculStatistique-Service/
├── Gateway-Service/
└── README.md
```

Chaque service possède son propre `pom.xml`, son code source et les
fichiers utilisés pour construire son image Docker.

Le fichier `docker-compose.yaml` se trouve à la racine. Il permet de
lancer les différents conteneurs ensemble. La configuration de
Prometheus et celle de Grafana se trouvent dans le dossier `monitoring`.

**Remarque :** le dossier est nommé `Caculatrice-Service` dans le dépôt.
Il faut garder exactement cette orthographe dans les fichiers qui
utilisent ce chemin, notamment sous Linux où les noms sont sensibles à
la casse.

## 5. Démarrer l'application

### Avec Docker Compose

Ouvrir un terminal à la racine du projet et lancer :

``` powershell
docker compose up -d --build
```

Pour voir les conteneurs démarrés :

``` powershell
docker compose ps
```

Pour arrêter l'application :

``` powershell
docker compose down
```

Si l'on veut aussi supprimer les volumes et les données qu'ils
contiennent (par exemple les données MySQL), utiliser :

``` powershell
docker compose down -v
```

Attention : cette dernière commande supprime les données conservées dans
les volumes.

### Sans Docker

Il est également possible de lancer les services séparément pour le
développement.

Dans ce cas, il faut d'abord démarrer MySQL et créer la base
`calculdb1`. Ensuite, lancer les services dans cet ordre : Eureka,
Caculatrice, CalculStatistique et enfin Gateway.

Exemple pour démarrer Eureka sous Windows :

``` powershell
cd Eureka-Service
.\mvnw.cmd spring-boot:run
```

Pour compiler un service :

``` powershell
mvn clean package
```

Après la compilation, le fichier JAR est placé dans le dossier `target`.
Il peut être lancé avec `java -jar`, en utilisant le nom exact du
fichier généré. Par exemple :

``` powershell
java -jar target/Caculatrice-Service-0.0.1-SNAPSHOT.jar
```

## 6. Faire quelques tests

Une fois les services lancés, on peut vérifier leur fonctionnement avec
les adresses suivantes.

  -------------------------------------------------------------------------------------------------------------
  Test                                Adresse
  ----------------------------------- -------------------------------------------------------------------------
  Interface Eureka                    `http://localhost:8761`

  Somme directement sur Caculatrice   `http://localhost:8084/api/calcul/somme?a=10&b=20`

  Liste des résultats enregistrés     `http://localhost:8084/api/calcul/resultats`

  Moyenne sur le service statistique  `http://localhost:8083/api/stats/moyenne?a=10&b=20`

  Somme en passant par Gateway        `http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20`
  -------------------------------------------------------------------------------------------------------------

On peut aussi tester la somme depuis PowerShell :

``` powershell
curl.exe "http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20"
```

Avec les valeurs `10` et `20`, le résultat attendu est `30.0`.

Pour vérifier l'enregistrement des services, ouvrir l'interface Eureka
sur `http://localhost:8761`. Les services démarrés doivent apparaître
avec le statut `UP`.

## 7. Utilisation de Docker

Chaque service dispose d'un Dockerfile en plusieurs étapes.

La première étape sert à construire l'application avec Maven et le JDK
17. Les dépendances sont téléchargées et le projet est compilé. Dans la
deuxième étape, le JAR est copié dans une image d'exécution plus légère
basée sur `eclipse-temurin:17-jre`.

Les fichiers `.dockerignore` évitent d'envoyer certains fichiers
inutiles pendant la construction, comme `target`, `.git`, `.idea`,
`.vscode`, `*.iml` et `*.log`.

Le fichier `docker-compose.yaml` rassemble les paramètres nécessaires au
démarrage :

-   les services et leurs dépendances ;
-   le contrôle de disponibilité de MySQL avec `healthcheck` ;
-   les variables utilisées pour la connexion à MySQL et à Eureka ;
-   le volume `mysql-data` pour garder les données ;
-   Prometheus et Grafana.

À l'intérieur de Docker, un service doit utiliser le nom du conteneur ou
du service pour communiquer avec un autre. Par exemple, la base de
données est accessible avec le nom `mysql`. Il ne faut pas utiliser
`localhost` pour joindre un autre conteneur.

## 8. Pipeline GitHub Actions

Le pipeline est défini dans le fichier `.github/workflows/ci.yaml`.

Il peut être lancé automatiquement lors d'un `push` ou d'une
`pull request` vers `main`. Il peut aussi être déclenché par un tag de
version (`v*.*.*`) ou manuellement avec `workflow_dispatch`.

### Les étapes du pipeline

  -----------------------------------------------------------------------
  Job                                 Description
  ----------------------------------- -----------------------------------
  `build-test`                        Compile et teste les quatre
                                      services avec Java 17 et Maven. Un
                                      conteneur MySQL est utilisé pour
                                      les tests qui en ont besoin. Les
                                      fichiers JAR sont ensuite conservés
                                      comme artefacts.

  `docker-publish`                    Construit les images Docker et les
                                      envoie sur Docker Hub. Cette étape
                                      n'est pas exécutée pour les pull
                                      requests.

  `compose-test`                      Démarre les services avec Docker
                                      Compose, vérifie que Gateway
                                      répond, affiche les logs puis
                                      arrête les conteneurs.
  -----------------------------------------------------------------------

Le job de compilation prévoit également de nouvelles tentatives en cas
de certaines erreurs temporaires de téléchargement depuis Maven Central,
comme une réponse `429`.

### Configuration du compte Docker Hub

Dans le dépôt GitHub, aller dans :

**Settings → Secrets and variables → Actions**

Ajouter les deux valeurs suivantes :

  -----------------------------------------------------------------------
  Type                    Nom                     Valeur
  ----------------------- ----------------------- -----------------------
  Variable                `DOCKERHUB_USERNAME`    Nom d'utilisateur
                                                  Docker Hub

  Secret                  `DOCKERHUB_TOKEN`       Token Docker Hub avec
                                                  les droits Read & Write
  -----------------------------------------------------------------------

Le token doit rester dans les secrets GitHub. Il ne faut pas l'écrire
directement dans les fichiers du projet.

### Noms des images

Les images publiées utilisent les noms suivants :

``` text
<utilisateur>/eureka-service
<utilisateur>/calculatrice-service
<utilisateur>/calculstatistique-service
<utilisateur>/gateway-service
```


### Envoyer une version

Pour créer un tag et l'envoyer sur GitHub :

``` powershell
git tag v1.0.0
git push origin v1.0.0
```

Avec ce pipeline, la compilation et les tests sont lancés sans devoir
faire toutes les opérations manuellement. Les images peuvent aussi être
publiées automatiquement et les résultats des exécutions restent
consultables dans l'onglet Actions.

## 9. Monitoring

Le suivi des services se fait avec Prometheus et Grafana.

Le fonctionnement est le suivant :

``` text
Services Spring Boot
       |
       | /actuator/prometheus
       v
   Prometheus
       |
       v
    Grafana
```

### Dépendances à ajouter

Pour exposer les métriques, les services utilisent Spring Boot Actuator
et Micrometer avec le registre Prometheus. Les dépendances
correspondantes dans le `pom.xml` sont :

``` xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <scope>runtime</scope>
</dependency>
```

### Configuration

Dans `docker-compose.yaml`, les variables suivantes permettent d'exposer
les endpoints nécessaires et d'ajouter le nom de l'application aux
métriques :

``` yaml
MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE: "health,info,prometheus"
MANAGEMENT_METRICS_TAGS_APPLICATION: "<nom-du-service>"
```

Il faut remplacer `<nom-du-service>` par le nom correspondant à chaque
application.

### Vérifier Prometheus et Grafana

Les adresses utiles sont :

  ---------------------------------------------------------------------------------
  Élément                             Adresse
  ----------------------------------- ---------------------------------------------
  Métriques du service de calcul      `http://localhost:8084/actuator/prometheus`

  État des cibles Prometheus          `http://localhost:9090/targets`

  Interface Grafana                   `http://localhost:3000`
  ---------------------------------------------------------------------------------

Les identifiants initiaux indiqués dans la configuration sont `admin` /
`admin`, si ces valeurs n'ont pas été modifiées.

Sur la page `/targets` de Prometheus, les cibles configurées doivent
être accessibles et afficher le statut `UP`.

### Importer un tableau de bord Grafana

Pour afficher les métriques JVM :

1.  ouvrir **Dashboards → New → Import** ;
2.  saisir l'identifiant `4701` puis cliquer sur **Load** ;
3.  sélectionner Prometheus comme source de données ;
4.  terminer l'importation.

Si le label `application` est bien présent dans les métriques, la liste
**Application** permet de choisir le service à afficher.

Pour générer quelques requêtes de test depuis PowerShell :

``` powershell
1..30 | ForEach-Object {
    curl.exe -s "http://localhost:8181/calculatrice-service/api/calcul/somme?a=$_&b=5"
}
```

La requête PromQL suivante permet d'afficher le nombre de requêtes par
seconde pour chaque application :

``` promql
sum by (application) (rate(http_server_requests_seconds_count[1m]))
```

## 10. Erreurs rencontrées

Voici quelques problèmes possibles pendant la configuration et leur
solution.

  ----------------------------------------------------------------------------------
  Message ou problème                Cause possible          Solution
  ---------------------------------- ----------------------- -----------------------
  `Username and password required`   Nom d'utilisateur ou    Vérifier
                                     token Docker Hub        `DOCKERHUB_USERNAME` et
                                     manquant dans GitHub    `DOCKERHUB_TOKEN`.

  `401 ... insufficient scopes`      Le token ne permet pas  Créer un token avec les
                                     de publier des images   droits Read & Write.

  `incorrect username or password`   Identifiants incorrects Vérifier les
                                     ou token mal copié      identifiants avec
                                                             `docker login` et
                                                             mettre à jour le secret
                                                             si nécessaire.

  `429 Too Many Requests` pendant    Limitation temporaire   Relancer le job et
  Maven                              de Maven Central        vérifier les nouvelles
                                                             tentatives prévues dans
                                                             le workflow.

  Page Whitelabel 404                L'adresse appelée ne    Vérifier le chemin de
                                     correspond pas à une    l'endpoint et utiliser
                                     route définie           les URL de la section
                                                             6.

  404 sur `/actuator/prometheus`     Endpoint non exposé ou  Vérifier Actuator,
                                     dépendance manquante    Micrometer et la
                                                             configuration
                                                             d'exposition, puis
                                                             reconstruire le
                                                             service.

  `not a directory` avec             Le chemin monté par     Vérifier que
  `prometheus.yml`                   Docker ne correspond    `prometheus.yml` existe
                                     pas au type de fichier  bien comme fichier à
                                     attendu                 l'emplacement indiqué.

  Lombok déclaré plusieurs fois      Dépendance dupliquée    Supprimer la
                                     dans le `pom.xml`       déclaration en double.
  ----------------------------------------------------------------------------------

## 11. Informations sur le projet

-   Nom :Montaha ghamem
