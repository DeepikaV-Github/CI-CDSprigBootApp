# Use Java 24 runtime to match your build
FROM openjdk:24-slim

WORKDIR /app

COPY build/libs/assessment-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]

