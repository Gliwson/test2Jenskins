# test2Jenskins

Projekt testowy do ćwiczeń z Jenkinsem/Git (cherry-pick) i Dockerem: moduł `demo` to prosta aplikacja
Spring Boot 2.3 z klientem Spring Cloud Config.

```bash
./mvnw package
CONFIG_SERVER_URI=http://host:8088 docker compose up --build   # port 8085
```
