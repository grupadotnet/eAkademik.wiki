Wykaz endpointów, które powinny znaleźć się wewnątrz backendu

Każdy endpoint zaczyna się od _/api_

**Szczegóły endpointów dostępne są w Swaggerze**

## Autoryzacja
- POST: /api/auth/login - logowanie do aplikacji

## Użytkownicy systemowi
- GET: /api/users - pobranie wszystkich użytkowników
- GET: /api/users/{id} - pobranie użytkownika
- POST: /api/users - tworzenie użytkownika
- PATCH: /api/users/{id} - aktualizacja użytkownika
- DELETE: /api/users/{id} - usunięcie użytkownika