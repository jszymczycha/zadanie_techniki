# TaskFlow

## Opis projektu

**TaskFlow** to prosty system do zarządzania zadaniami w zespole, wykonany w technologii **klient–serwer** w ramach przedmiotu **Techniki Internetowe**.

Aplikacja umożliwia rejestrację i logowanie użytkowników, zarządzanie rolami oraz przydzielanie i realizację zadań w zespole. Projekt został wykonany z naciskiem na poprawność technologiczną, estetykę interfejsu oraz zgodność ze standardem HTML5 (W3C).

---

## Funkcjonalności

### Użytkownik
- rejestracja i logowanie do systemu,
- podgląd przypisanych zadań,
- oznaczanie zadań jako wykonane,
- wylogowanie z aplikacji.

### Administrator
- logowanie do panelu administratora,
- przegląd listy użytkowników,
- dodawanie zadań i przypisywanie ich do użytkowników,
- podgląd statusu realizacji zadań.

---

## Wykorzystane technologie

### Backend
- Node.js
- Express
- MongoDB (MongoDB Atlas)
- Mongoose
- express-session

### Frontend
- HTML5
- EJS
- CSS3 (własne style, bez frameworków)

### Narzędzia
- Visual Studio Code
- npm
- Git / GitHub

---

## Baza danych

Projekt wykorzystuje dokumentową bazę danych **MongoDB**.

Główne kolekcje:
- `users` – dane użytkowników (email, hasło, rola),
- `tasks` – zadania (tytuł, przypisany użytkownik, status).

Relacja pomiędzy zadaniem a użytkownikiem została zrealizowana za pomocą `ObjectId` oraz mechanizmu `populate()`.

---

## Uwierzytelnianie i autoryzacja

- uwierzytelnianie oparte o sesje (`express-session`),
- role użytkowników: `user` oraz `admin`,
- dostęp do panelu administratora wyłącznie dla użytkowników z rolą `admin`,
- zabezpieczenie tras wymagających zalogowania.

---

## Instrukcja uruchomienia projektu (lokalnie)

### 1. Klonowanie repozytorium
```bash
git clone <adres_repozytorium>
cd server
