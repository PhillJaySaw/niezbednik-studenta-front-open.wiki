Do dodawania danych do bazy używamy Reduxa, dzięki czemu po dodaniu danych możemy od razu zaktualizować store o te dane i wyświetlić je na ekranie bez potrzeby odświeżania strony. Akcja odpowiedzialna za wysyłanie danych znajduje się w `store/reducers` w pliku `actions.js` w odpowiednim katalogu.

Przykładowe użycie:
```javascript
addData({dane})
```
W parametrach przekazujemy w postaci obiektu dane, które mają zostać wprowadzone do bazy. Funkcja wysyła metode POST na określony endpoint przygotowany przez back-end. Aby dodać dane do niektórych z tabel potrzebujemy uprawnień administratora, dlatego w headers przekazujemy nasz token i secretToken pobierany podczas logowania do aplikacji. Jeżeli response ma status 200 (dane zostały dodane do bazy) zostaje wywołana metoda pobierająca dane i aktualizowany jest store. Funkcję wywołujemy w odpowiednim miejscu w komponencie. Dodatkowo przekazujemy ją w `mapDispatchToProps`:
```javascript
const mapDispatchToProps = (dispatch) => ({
    addData: ({dane}) => dispatch(addData({dane}))
})
```