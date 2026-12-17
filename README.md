# AllegroBridge

Aplikacja webowa integrująca Allegro REST API
z systemem Comarch ERP Optima.

## Cel aplikacji

AllegroBridge jest projektem edukacyjnym realizowanym
w ramach zajęć dotyczących rozszerzeń systemów ERP.

Celem aplikacji jest automatyzacja procesu obsługi
zamówień internetowych oraz ograniczenie konieczności
ręcznego przepisywania danych do systemu ERP.

## Planowane funkcjonalności

- Pobieranie zamówień z Allegro Sandbox.
- Przeglądanie i filtrowanie zamówień.
- Weryfikacja danych zamówienia.
- Dopasowywanie produktów do kartotek ERP.
- Obsługa kontrahentów.
- Wystawianie faktur sprzedaży.
- Historia operacji i zapobieganie duplikatom.

## Integracja z Allegro REST API

Aplikacja wykorzystuje środowisko testowe Allegro Sandbox.

Mechanizm autoryzacji: OAuth 2.0 Authorization Code Flow.

Zakres uprawnień:
- allegro:api:orders:read

Aplikacja nie jest przeznaczona do obsługi
produkcyjnych kont sprzedażowych.

## Technologie

- Java 21
- Spring Boot
- Thymeleaf
- PostgreSQL
- Microsoft SQL Server
- Comarch ERP Optima DEMO

## Status projektu

Wersja rozwojowa: 0.2.0

## Kontakt

Kontakt z autorem jest możliwy poprzez sekcję
Issues w niniejszym repozytorium.
