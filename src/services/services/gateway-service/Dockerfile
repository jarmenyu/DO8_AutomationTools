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

CMD ["./wait-for-it.sh", "-t", "30", "session-service:8081", "--", \
    "./wait-for-it.sh", "hotel-service:8082", "--", \
    "./wait-for-it.sh", "booking-service:8083", "--", \
    "./wait-for-it.sh", "payment-service:8084", "--", \
    "./wait-for-it.sh", "loyalty-service:8085", "--", \
    "./wait-for-it.sh", "report-service:8086", "--", \
    "java", "-jar", "/app/program.jar"]