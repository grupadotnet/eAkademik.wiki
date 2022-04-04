## Ułożenie komponentów:
- Wszystkie generyczne (reużywalne w obrębie całego projektu) komponenty znajdują się w katalogu `src/components` np. `/src/components/buttons`
- Każdy komponent jest reeksportowany przez plik index.ts, znajdujący się w głównym katalogu danego komponentu
- Wszystkie funkcjonalności będą tworzone wewnątrz katalogu `src/features` np. `src/features/auth`

## Typowanie
- W projekcie korzystamy z TypeScript'a do typowania danych
- Typy ustalane są per moduł/komponent, staramy się unikać tworzenia globalnych typów

## React
- Korzystamy tylko z komponentów funkcyjnych

## UX
- Każda asynchroniczna akcja musi pokazywać jakiegoś loading spinnera
- Błędy aplikacji powinny zostać odpowiednio obsłużone