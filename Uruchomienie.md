## Wymagania środowiskowe
- [Java 15.0.2](https://jdk.java.net/15/)
  - kompilacja powiedzie się również przy pomocy starszej wersji javy, ale w przyszłości może pojawić się konieczność użycia funkcjonalności dostepnych tylko w nowszej wersji języka
- [Maven 3.6.3](https://maven.apache.org/install.html)
- [MySQL 8.0](https://dev.mysql.com/downloads/mysql/)
- [Node.js](https://nodejs.org/en/)

## Instrukcja kompilacji
1. Upewnić się, że usługa MySQL80 działa.
2. Otworzyć plik setup.sql w programie MySQL Workbench i wykonać go (ctrl + shift + enter).
    - Tworzy bazę danych o nazwie 'chatter'
    - Tworzy użytkownika 'springuser', który jest wykorzystywany przez aplikację backendową do komunikacji z bazą danych
    - Nadaje konieczne uprawnienia użytkownikowi springuser
    - Ustawia czas w środowisku MySQL
3. W folderze src\main\js\com\chatter wykonać komendy:
    - ```
      npm install
      ```
    - Pobieranie wymaganych bibliotek
    - ```
      npm start
      ```
    - Uruchomienie aplikacji frontendowej
4. W pobranym repozytorium wykonać komendę:
    - ```
      mvn spring-boot:run
      ```
    - Uruchomienie aplikacji backendowej
5. Strona dostepna jest pod adresem [localhost:3000](http://localhost:3000/).