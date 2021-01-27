Do usuwania danych do bazy używamy Reduxa, dzięki czemu po usunięciu danych możemy od razu zaktualizować store o te dane i wyświetlić je na ekranie bez potrzeby odświeżania strony. Akcja odpowiedzialna za usuwanie danych znajduje się w `store/reducers` w pliku `actions.js` w odpowiednim katalogu.

Przykładowe użycie:
```javascript
delete[NazwaElementu](id)
```
Funkcja wysyła metode DELETE na określony endpoint przygotowany przez back-end. Aby usunąć dane potrzebujemy uprawnień administratora, dlatego w headers przekazujemy nasz token i secretToken pobierany podczas logowania do aplikacji. Jeżeli response ma status 200 to zapytanie zwraca nam id usuniętego obiektu dzięki czemu możemy ten obiekt usunąć w storze Funkcję wywołujemy w odpowiednim miejscu w komponencie. Dodatkowo przekazujemy ją w `mapDispatchToProps`:
```javascript
const mapDispatchToProps = (dispatch) => ({
    delete[NazwaElementu]: (id) => dispatch(delete[NazwaElementu](id))
})
```