Objective:
Zaimplementuj w module gateway-service pełny flow logowania przez GitHub Enterprise oraz mechanizm wystawiania wewnętrznego tokena JWT (Identity Propagation).
Task Details:
Dependencies:
Dodaj do pom.xml (lub sprawdź czy są):
spring-boot-starter-oauth2-client
com.nimbusds:nimbus-jose-jwt (do obsługi JWT i JWKS)
spring-boot-starter-web (dla Gateway MVC)
OAuth2 Configuration:
Skonfiguruj w application.yml logowanie OAuth2 dla dostawcy github. Użyj zmiennych środowiskowych:
GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET
GITHUB_ENTERPRISE_URL (jako baza dla authorization-uri, token-uri itp.)
GitHub Teams Fetching:
Stwórz serwis, który po udanym zalogowaniu (używając tokena użytkownika z GitHuba) pobierze listę jego zespołów z API: GET /user/teams.
Internal JWT Generator (RS256):
Stwórz komponent KeyManager, który przy starcie aplikacji generuje parę kluczy RSA (2048 bit).
Zaimplementuj InternalJwtService, który tworzy token JWT podpisany kluczem prywatnym.
Claims: sub (login z GitHuba), email, teams (lista pobranych zespołów), iss (idp-gateway).
JWKS Endpoint:
Wystaw publiczny endpoint GET /.well-known/jwks.json, który udostępnia klucz publiczny w standardzie JWK (użyj nimbus-jose-jwt), aby inne serwisy mogły go pobrać.
Security Filter Chain:
Skonfiguruj SecurityFilterChain tak, aby każda ścieżka wymagała autentykacji OAuth2.
Po zalogowaniu, sesja powinna być utrzymywana w standardowym HttpSession (ciastko).
Test Endpoint:
Stwórz kontroler UserController z endpointem GET /api/me, który:
Pobiera aktualnie zalogowanego użytkownika.
Generuje dla niego Internal JWT.
Zwraca JSON-a z danymi użytkownika oraz wygenerowanym tokenem (do celów testowych).
Coding Standards:
Używaj Java Record dla modeli danych.
Używaj @Slf4j i @RequiredArgsConstructor.
Kod musi być kompatybilny z Jakarta EE 10 (Spring Boot 4).
Output:
Wygeneruj kompletną konfigurację application.yml oraz klasy Javy niezbędne do uruchomienia tego przepływu.
