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

Na podstawie wieku użytkownika gra ustala poziom trudności zmieniając liczbę bloczków na planszy. Bloczki zaczynają pojawiać się od góry, schodząc coraz niżej. Minimalna liczba bloczków to 5 dla wieku 5 lat i niżej, rośnie ona o 1 z każdym kolejnym rokiem osiągając maksimum 20 bloczków dla 20 lat i więcej.

n = min(20, max(5, wiek))

## Quiz

### Wymagania funkcjonalne

- Losowanie pytań z pliku
- Wyświetlanie pytania z 4 dostępnymi odpowiedziami
- Przejście do kolejnego pytania po udzieleniu odpowiedzi lub po upłynięciu czasu
- Zakończenie gry po odpowiedzeniu na 5 pytań
- Wyświetlanie czasu do końca pytania
- Wybór pytań w zależności od poziomu trudności
- Przekazywanie uzyskanego wyniku
- Wyświetlanie instrukcji na górze gry

### Wymagania niefunkcjonalne

- Kompatybilność interfejsu z serwerem
- Białe tło, bardzo kolorowe pola z odpowiedziami i pytaniem
- Dostosowanie wyglądu i sterowania do smartfonów
- Brak zależności sieciowych

### Opis

Gracz odpowiada na zadawane pytania dotykając jednej z 4 odpowiedzi. Po udzieleniu odpowiedzi lub po upłynięciu ustalonego czasu gracz przechodzi do kolejnego pytania. Po 5 pytaniach gra kończy się. Za każdą poprawną odpowiedź gracz otrzymuje 0.2 punktu, za błędną 0. Wynik końcowy to suma punktów za wszystkie pytania 0.2*k, gdzie k to liczba poprawnych odpowiedzi.

#### Instrukcja

_Odpowiedz na 5 pytań wybierając poprawne odpowiedzi. Za błędną odpowiedź nie tracisz punktów. Pamiętaj, aby zdążyć przed końcem czasu._

#### Poziom trudności

Na podstawie wieku użytkownika zostaje on zakwalifikowany do odpowiedniego poziomu trudności.
5 lat lub mniej - 1, od 6 do 10 lat - 2, od 11 do 15 lat - 3, od 16 do 20 lat - 4, od 21 wzwyż - 5.
Pytania losowane graczom nalezą tylko do ich poziomu trudności. Poziom 1 zawiera bardzo łatwe pytania i dotyczy tematów interesujących dla dzieci. Czym większy poziom tym pytania są trudniejsze i dotyczą bardziej naukowych tematów.