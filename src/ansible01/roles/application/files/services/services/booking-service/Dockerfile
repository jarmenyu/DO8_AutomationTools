FROM openjdk:8-jdk-alpine as builder

WORKDIR /build

COPY .mvn .mvn
COPY pom.xml .
COPY mvnw .

RUN chmod +x ./mvnw

RUN apk update && apk upgrade && apk add --no-cache bash

RUN ./mvnw dependency:go-offline

COPY src src

RUN ./mvnw package -DskipTests

FROM openjdk:8-jdk-alpine

COPY --from=builder build/target/*.jar /app/program.jar

COPY wait-for-it.sh .

RUN chmod +x ./wait-for-it.sh
RUN apk add --no-cache bash

CMD ["./wait-for-it.sh", "postgres:5432", "--", \
    "./wait-for-it.sh", "rabbitmq:5672", "--", \
    "./wait-for-it.sh", "hotel-service:8082", "--", \
    "./wait-for-it.sh", "payment-service:8084", "--", \
    "./wait-for-it.sh", "loyalty-service:8085", "--", \
    "java", "-jar", "/app/program.jar"]