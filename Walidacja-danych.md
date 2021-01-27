Funkcje odpowiedzialne za walidację danych dodawanych do bazy znajdują się w `helpers/Functions/ValidationFunctions`.

## Puste pole
Do walidacji czy dane, które chcemy wprowadzić do bazy są puste służy funkcja `validationIsEmpty`.

Przykładowe użycie:
```javascript
validationIsEmpty(content)
```
gdzie parametr `content` jest typu String.
Jako parametr przekazujemy treść którą chcemy dodać do bazy. Funkcja zwraca wartość true / false w zależności czy dane zawierają treść.

## Poprawny link
Do walidacji poprawności linku służy funkcja `validationUrl`.

Przykładowe użycie:
```javascript
validationUrl(url)
```
gdzie parametr `url` jest typu String.
Jako parametr przekazujemy link: parametr `url` typu String. Funkcja ma odpowiedni wzór url, do którego porównywany jest link przekazany w parametrze. W zależności od jego poprawności funkcja zwraca wartość true / false.

## https:// poprzedzające link
Do sprawdzenia czy należy dodać do stringa przechowującego link prefiks 'https://' w celu prawidłowego przekierowywania na stronę służy funkcja `validationHttp`.

Przykładowe użycie:
```javascript
validationHttp(url)
```
gdzie parametr `url` jest typu String.
Jako parametr przykazujemy link. Funkcja zwraca wartość true / false w zależności od tego czy link poprzedza ciąg znaków 'http'. Funkcja z założenia wykonywana jest na stringach, dla których uprzednio funkcja validationUrl zwróciła wartość true. 

## Poprawne dane przedmiotu
Do sprawdzenia poprawności danych przedmiotu służy funkcja `isValidDataCourses`.

Przykładowe użycie:
```javascript
isValidDataCourses(courseName, firstLink, links, selectedDegree, selectedTerm, selectedStudiesMajor, selectedTutors)
```
gdzie parametry `courseName`, `firstLink` są typu String, parametry `links`, `selectedDegree`, `selectedTerm`, `selectedStudiesMajor`, `selectedTutors` są typu `[]` i zawierają obiekty typu String.
Parametry stanowią nazwę, link podany jako pierwszy, listę pozostałych linków, tablice zawierające kolejno: stopnie studiów na których uczony jest przedmiot, semestr, kierunek i prowadzących. Funkcja sprawdza dla każdego z parametrów czy nie jest on odpowiednio pustym stringiem lub pustą tablicą, weryfikuje czy nazwa przedmiotu rozpoczyna się wielką literą oraz poprawność formatu linków. Funkcja zwraca wartość true / false w zależności od poprawności danych oraz w przypadku jej braku wyświetla odpowiedni komunikat informujący które z danych są niepoprawne.

## Poprawne dane prowadzącego
Do sprawdzenia poprawności danych prowadzącego służy funkcja `isValidDataTutors`.

Przykładowe użycie:
```javascript
isValidDataTutors(name, surname, page)
```
gdzie parametry `name`, `surname`, `page` są typu String.
Parametry stanowią imię, nazwisko i link do strony prowadzącego. Funkcja sprawdza dla każdego z parametrów czy nie jest on pustym stringiem oraz weryfikuje poprawność formatu imienia, nazwiska oraz linku. Funkcja zwraca wartość true / false w zależności od poprawności danych oraz w przypadku jej braku wyświetla odpowiedni komunikat informujący które z danych są niepoprawne.