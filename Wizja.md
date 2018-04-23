# Wizja

W ramach projektu zostaną wykonane dwa komponenty-gry: Arkanoid oraz Quiz. Będą one częścią większego systemy i wraz z innymi grami będą udostępniane przez serwer użytkownikom korzystającym z przeglądarek internetowych w telefonie.

## Arkanoid

### Wymagania funkcjonalne

- Sterowanie paletką na boki
- Piłeczka odbijająca się od paletki, ścian i zbijająca bloczki
- Zakończenie gry gdy piłeczka spadnie za paletkę, gdy zostaną zbite wszystkie bloczki lub upłynie czas
- Generowanie liczby bloczków w zależności od poziomu trudności, zaczynając od góry
- Przekazywanie uzyskanego wyniku
- Wyświetlanie instrukcji na górze gry

### Wymagania niefunkcjonalne

- Kompatybilność interfejsu z serwerem
- Białe tło, bardzo kolorowe bloczki, paletka i piłka
- Dostosowanie wyglądu i sterowania do smartfonów
- Brak zależności sieciowych

### Opis

Gracz steruje paletką na boki odbijając spadającą w dół piłkę tak, aby ta zbijała umieszczone u góry różnokolorowe bloczki. Jeśli gracz nie trafi w piłkę i ta spadnie na dół, przegrywa. Gra ma ustalony maksymalny czas po którym, o ile nie zakończyła się wcześniej, kończy się gra. Jeśli gracz wygra, jego wynik to 1. Jeśli gracz przegra, jego wynik to 3k/4n, gdzie k to liczba zbitych bloczków, a n to początkowa liczba bloczków na planszy.

#### Instrukcja

_Steruj paletką na boki dotykając ekran z lewej lub prawej strony. Zbij wszystkie bloczki odbijając piłkę od paletki żeby wygrać. Jeśli piłka spadnie na dół ekranu lub czas minie przegrasz._

#### Poziom trudności

Na podstawie wieku użytkownika gra ustala poziom trudności zmieniając liczbę bloczków na planszy. Bloczki zaczynają pojawiać się od góry, schodząc coraz niżej. Minimalna liczba bloczków to 5 dla wieku 5 lat i niżej, rośnie o 1 z każdym kolejnym rokiem osiągając maksimum 20 bloczków dla 20 lat i więcej.

n = min(20, max(5, wiek))