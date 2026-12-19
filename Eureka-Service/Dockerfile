# ---- build stage ----
#débuter d'une image contient Maven et JDK17
FROM maven:3.9-eclipse-temurin-17 AS build
#créer le dossier de travaille
WORKDIR /app
#copier pom.xmlet télécharger les dépondence
COPY pom.xml .
RUN mvn -B dependency:go-offline
#copier le code source et compiler le jar dans /app/target/ 
COPY src ./src
#-DskipTests : ne pas tester pour complier rapidement
RUN mvn -B clean package -DskipTests 

# ---- run stage ----
#petit et fraiche image avec uniquement java
FROM eclipse-temurin:17-jre
#copier le jar de stage 1 et le renommer app.jar
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
#
EXPOSE 8761
#la commande run quand le contenaire début, 
ENTRYPOINT ["java", "-jar", "app.jar"]