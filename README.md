# test2Jenskins

Demo Spring Boot 2.3 (Java 8) z Spring Cloud Config — projekt testowy pod Jenkinsa/CI.

## Uruchomienie
```
mvn -B verify
CONFIG_SERVER_URI=http://localhost:8888 java -jar demo/target/backend.jar
docker compose up --build   # port 8085 -> 8080
```
Endpointy: `GET /`, `GET /two`.

Uwaga: Spring Boot 2.3.3 / Hoxton.SR8 są EOL — zalecana aktualizacja.
