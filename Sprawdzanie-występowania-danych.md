Funkcje odpowiedzialne za sprawdzenie czy dane występują już w bazie przed dodaniem ich w celu uniknięcia powieleń znajdują się w `helpers/Functions/CheckFunctions`.

## Sprawdzanie czy prowadzący występuje w bazie.

Przykładowe użycie:
```javascript
checkIfTutorExist(name, surname, tutors)
```

Funkcja przyjmuje parametry `name` i `surname` typu String, stanowiące imię i nazwisko prowadzącego oraz `tutors` stanowiący listę obiektów wcześniej pobraną z bazy. Funckja sprawdza czy na liście znajduje się obiekt o podanych parametrach i zwraca wartość true w przypadku występowania obiektu ze zgodnością obu paremtrów oraz false w przeciwnym przypadku.

## Sprawdzanie czy podana nazwa występuje.

Przykład użycia:
```javascript
checkIfNameExist(name, data)
```
Funkcja przyjmuje parametry `name` typu String i `data` typu `[]` przechowujący obiekty z parametrem `name`.
Funkcja zwraca wartość true / false w zależności od występowania na liście obiektu o wartości parametru równej wartości parametru przekazanego w funkcji.

## Sprawdzanie czy podany link url występuje.

Przykład użycia:
```javascript
checkIfUrlExist(url, data)
```
Funkcja przyjmuje parametry `url` typu String i `data` typu `[]` przechowujący obiekty z parametrem `url`.
Funkcja zwraca wartość true / false w zależności od występowania na liście obiektu o wartości parametru równej wartości parametru przekazanego w funkcji.