Funkcje wyszukujące określonych danych znajdują się w `helpers/Functions/SearchFunctions`.

## Wyszukiwanie prowadzących

Przykładowe użycie:
```javascript
searchTutorFunction(value, data)
```

Funkcja przyjmuje parametry `value` typu String stanowiący ciąg znaków, który powinien rozpoczynać imię lub nazwisko prowadzącego i `data` typu `[]` przechowujący obiekty o parametrach typu String stanowiący listę prowadzących. Funkcja przeszukuje listę i zwraca obiekty o wartości parametrów odpowiadającej wartości parametru przekazanego w funkcji.

## Wyszukiwanie przedmiotów

Przykładowe użycie:
```javascript
searchCourseFunction(value, data)
```

Funkcja przyjmuje parametry `value` typu String stanowiący ciąg znaków, który powinien rozpoczynać nazwę przedmiotu i `data` typu `[]` przechowujący przedmioty w postaci obiektów. Funkcja przeszukuje listę i zwraca obiekty o wartości parametru `name` odpowiadającej wartości parametru przekazanego w funkcji.

## Wyszukiwanie przedmiotu po id

Przykład użycia:
```javascript
searchCourseById(id, data)
```

Funckja przyjmuje parametry `id` typu String stanowiący id przedmiotu oraz `data` typu `[]` przechowujący przedmioty w postaci obiektów. Funckja przeszkuje listę przedmiotów i zwraca nazwę przedmiotu o id przekazanym jako parametr funkcji.

## Wyszukiwanie posta

Przykładowe użycie:
```javascript
searchPostFunction(value, data)
```

Funkcja przyjmuje parametry `value` typu String stanowiący ciąg znaków, który powinien zawierać treść posta i `data` typu `[]` przechowujący posty w postaci obiektów. Funkcja przeszukuje listę i zwraca obiekty (posty) o wartości parametru `content` odpowiadającej wartości parametru przekazanego w funkcji.