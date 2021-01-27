Strona przedmiotów ma dwie zakładki: `moje przedmioty` zawierające listę grup przedmiotowych, których użytkownik jest członkiem oraz `katalog przedmiotów`, zawierający listę wszystkich przedmiotów.

## Dołączanie do grupy przedmiotowej:
Funkcja dołączania do grupy przedmiotowej znajduję się w komponencie `Courses/Course`.

Przykładowe użycie:
```javascript
fetchJoinToCourse()
```

Funkcja wysyła metodę POST na określony endpoint przygotowany przez backend. W endpoincie, na który wysyłana jest metoda, przekazujemy id przedmiotu, do którego grupy chcemy dołączyć. W headers przekazujemy token i secretToken pobierany podczas logowania.

## Opuszczanie przedmiotu
Funkcja odpowiedzialna za opuszczenie grupy przedmiotowej znajduję się w komponencie `Courses/Course/Forum/LeaveMessage`.

Przykładowe użycie:

```javascript
fetchLeaveGroup()
```
Funkcja wysyła metodę POST na określony endpoint przygotowany przez backend. W endpoincie, na który wysyłana jest metoda, przekazujemy id przedmiotu, do którego grupę chcemy opuścić. W headers przekazujemy token i secretToken pobierany podczas logowania. 
Po pomyślnym opuszczeniu grupy funkcja przenosi użytkownika do zakładki `moje przedmioty` ze zaktualizowaną listą.

## Sprawdzanie czy użytkownik należy do grupy przedmiotowej
Funkcja odpowiedzialna za sprawdzenie czy użytkownik jest członkiem grupy przedmiotowej znajduję się w Reduxie w `store/reducers/courses/actions.js`.

Przykładowe użycie:
```javascript
checkIfUserIsMember(id, oAuthToken, oAuthTokenSecret)
```

Funkcja jako parametry przyjmuje 3 Stringi: `id`, `token` oraz `secretToken` stanowiące id przedmiotu i dane użytkownika pobierane przy logowaniu. Funkcja wysyła metodę GET na endpoint przygotowany przez backend i zwraca wartość true / false.

## Sortowanie przedmiotów
Funkcja sortująca przedmioty znajduje się w komponencie `Courses/AllCourses`.

Przykładowe użycie:
```javascript
sortCourses(a,b)
```

Funkcja sortuje przedmioty w kolejności alfabetycznej.