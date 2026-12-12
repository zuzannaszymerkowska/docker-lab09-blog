# Blog App

## 1. Opis projektu

Aplikacja blogowa w architekturze wielokontenerowej uruchamiana przez Docker Compose. Serwis **nginx** nasłuchuje na porcie `80`, udostępnia statyczny interfejs frontendu oraz przekierowuje ruch do usługi **backend** (a opcjonalnie także do **adminer** pod `/adminer/`). Komunikacja z bazą **PostgreSQL** (`db`) i pamięcią podręczną **Redis** (`cache`) odbywa się w wewnętrznej sieci `backend`.

## 2. Diagram architektury

![img.png](img.png)

## 3. Wymagania

- Docker Desktop (lub Docker Engine oraz Docker Compose w wersji v2)
- Wolny port `80` na maszynie hosta
- Plik `.env` w katalogu głównym projektu

## 4. Instrukcja uruchomienia

1. Przejdź do katalogu projektu i przygotuj plik `.env` (np. z parametrami bazy danych):
   ```bash
   cd ~/docker-lab09/blog-app
   cat .env
   ```

2. Uruchom usługi w tle:
   ```bash
   docker compose up -d
   ```

3. Sprawdź status uruchomionych kontenerów:
   ```bash
   docker compose ps
   ```

4. *(Opcjonalnie)* Aby korzystać z panelu Adminer pod adresem `http://localhost/adminer/`, uruchom kontener `adminer-debug` w sieci `blog-app_backend`, podepnij go do sieci `blog-app_frontend` i przeładuj `nginx`:
   ```bash
   docker run -d --name adminer-debug --network blog-app_backend adminer
   docker network connect blog-app_frontend adminer-debug
   docker compose exec nginx nginx -s reload
   ```

## 5. Dostępne endpointy

- `http://localhost/` — strona główna i pliki statyczne frontendu
- `http://localhost/api/` — ruch API przekazywany do usługi `backend`
- `http://localhost/health` — endpoint sprawdzający stan działania usługi `backend`
- `http://localhost/adminer/` — interfejs Adminer do przeglądania bazy PostgreSQL (po włączeniu kontenera `adminer-debug` i reguły proxy w `nginx/default.conf`)

## 6. Zmienne środowiskowe

| Zmienna | Wartość domyślna | Opis |
| :--- | :--- | :--- |
| `POSTGRES_DB` | `blog` | Nazwa bazy danych PostgreSQL (`DB_NAME` w usłudze `backend`) |
| `POSTGRES_USER` | `postgres` | Nazwa użytkownika PostgreSQL (`DB_USER` w usłudze `backend`) |
| `POSTGRES_PASSWORD` | `super_secret_123` | Hasło użytkownika PostgreSQL (`DB_PASSWORD` w usłudze `backend`) |
| `DB_HOST` | `db` | Host bazy danych w sieci wewnętrznej |
| `REDIS_HOST` | `cache` | Host serwera Redis w sieci wewnętrznej |