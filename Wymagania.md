# Lista wymagań projektowych

### Instrukcja:
Priorytet jest tym wyższy im niższa wartość w nawiasach kwadratowych.
* 'I' ma wyższy priorytet niż 'II'.
* 'a' ma wyższy priorytet niż 'b'.
* Podstawowe wymagania mają priorytet 'I'. \
Przeszukiwanie listy po priorytecie można zrealizować wykorzystując funcję "znajdź" przeglądarki wpisując np: '[I.a'

1. #### Interfejs użytkownika.
    ---
    1. [I.a] Mechanizm logowania.
        1. [I.a.a] Login (unikalny)
        2. [I.a.b] Hasło
        3. [II.b] Email
            1. [II.b] Weryfikacja maila.
        4. [III.b] Logowanie przez:
            1. [III.b] Gmail
            2. [III.b] Facebook
    ---
    2. [I.b] Zarządzanie kontem.
        1. [I.b.a] Zmiana loginu.
        2. [II.d] Ustawianie awatara użytkownika.
        3. [I.b.c] Ustawienie krótkiego opisu, domyślnie pustego.
        3. [III.a] Zdjęcie profilowe.
        4. [II.a] Zmiana hasła za pomocą e-maila.
    ---
    3. [I.c] Publikowanie zawartości. Publikowana zawartość jest przypisywana do konta.
        1. [I.c.a] Linki.
        2. [II.f] Niewielkie obrazy.
            1. (Do zdefiniowania)
        3. [I.c] Opcje publikacji.
            1. [I.c.b] Na koncie. (Prywatne)
            2. [I.c.c] Publiczne 
            3. [I.c.d] Tylko dla określonych użytkowników (znajomych).
            4. [I.c.e] Tylko dla obserwujących.
    ---
    4. [III.d]Interakcje z postami.
        1. [III.d.a] Reakcje.
        2. [III.d.b] Komentarze.
            1. [III.d.e] Reakcje pod komentarzami.
        3. [III.d.c] Udostępnianie postu poprzez osadzenie go na swoim profilu.
        4. [III.d.a] Licznik reakcji.
        5. [III.d.b] Licznik komentarzy.
        6. [III.d.c] Licznik udostępnień.
    ---
    5. [III.h] Edytor tekstowy.
        1. [III.h.a] Emoji.
        2. [III.h.b] Formatowanie.
            
---
2. [I.d] Budowanie sieci społecznościowej.
    1. [I.d.a] Możliwość sprawdzenia czasu ostatniej obecności użytkownika na serwisie.
    2. [I.d.b] Możliwość obserwowania innych użytkowników.
        1. Zapraszanie do obserwowania użytkowników.
    3. [I.d.c] Lista znajomych.
        1. Zapraszanie do znajomych.
    4. [II.e] Blokowanie użytkowników.
    5. [II.g] Grupy tematyczne.
        1. Administratorzy grupy.
        2. Zarządzanie grupą:
            1. Dodawanie członków.
            2. Usuwanie członków.
    6. [I.d.d] Tagi dla postów.
---
3. [I.f] Powiadomienia.
    1. [III.c] Na pulpicie.
    2. [I.f.a] Zakładka z powiadomieniami.
    3. [II.c.c] Zapraszanie do obserwowania użytkowników.
    4. [II.c.d] Aktywność obserwowanych użytkowników.
---
4. [II.h]Komunikator.
    1. [II.h.a] Czaty prywatne.
    2. [II.h.b] Czaty grupowe.
        1. [II.h.c] Zmiana nazwy czatu.
        2. [II.h.d] Awatar czatu.
        3. [II.h.e] Administratorzy czatu.
        4. [II.h.b] Dodawanie użytkowników.
        5. [II.h.b] Usuwanie użytkowników.
---
5. [I.e] Baza danych.
    1. Przeszukiwanie po:
        1. [I.e.a] Treści linka.
        2. [I.e.b] Tytule wiadomości.
        3. [I.e.c] Loginie użytkownika.
        4. [I.e.d] Tagach postu.
        5. [I.e.e] Treści wiadomości.
        6. [II.g.a] Nazwie grupy.
        7. [II.i] Ograniczenia dla czasu publikacji.
    2. Przechowywanie opublikowanej zawartości.
        1. [I.g.a] Wiadomości tekstowe.
        2. [II.f] Opublikowane grafiki.
        3. [I.g.b] Linki.
        4. [I.g.c] Lista obserwowanych użytkowników.
        5. [I.g.c] Lista znajomych.
        6. [II.i] Czas publikacji treści.
---
6. [I.g] Strona główna.
    1. [I.g.a] Wyświetlanie postów znajomych.
    2. [I.g.b] Wyświetlanie postów użytkowników obserwowanych.
    3. [III.e] Wyświetlanie reklam.
    4. [I.g.c] Możliwość wyboru wyświetlanej zawartości.
---
7. [III.g] Analityka.
    1. Wyświetlanie wykresów względem czasu:
        1. Dla użytkownika:
            1. [III.g.b] Listy obserwujących.
            2. [III.g.b] Listy znajomych.
            2. [III.g.c] Reakcji pod postem.
            3. [III.g.d] Komentarzy pod postem.
            4. [III.g.e] Udostępnień postu.
        2. Dla wszystkich użytkowników:
            1. [III.g.a] Liczba postów z danym tagiem (popularność tagu).
---

### Wymagania niefunkcjonalne:
1. [I.h.a] Jednolita szata graficzna.
2. [I.h.b] Logo. \
     ![logo](logo.png)
3. [II.j.a] Tryb ciemny.
    1. [II.j.b] Możliwość przełączania się pomiędzy trybami jasnymi i ciemnymi.
    2. [II.j.c] Przypisanie preferowanego trybu do konta użytkownika.

## Strona gówna:
 - [Home](Home)
<!---komentarz-->
