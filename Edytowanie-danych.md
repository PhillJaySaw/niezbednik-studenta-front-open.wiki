Edytowanie danych działa na takiej samej podstawie jak dodawanie danych do bazy. Jedyną różnicą jest to, że podczas edycji wysyłamy też id obiektu, które edytujemy.
Do edytowania danych do bazy używamy Reduxa, dzięki czemu po edycji danych możemy od razu zaktualizować store o te dane i wyświetlić je na ekranie bez potrzeby odświeżania strony. Akcja odpowiedzialna za wysyłanie danych znajduje się w `store/reducers` w pliku `actions.js` w odpowiednim katalogu.

Przykładowe użycie:
```javascript
editData({dane})
```
W parametrach przekazujemy w postaci obiektu dane, które mają zostać wprowadzone do bazy (ważne, aby tutaj przekazać też id obiektu, który edytujemy). Funkcja wysyła metode PUT na określony endpoint przygotowany przez back-end. Aby edytować dane potrzebujemy uprawnień administratora, dlatego w headers przekazujemy nasz token i secretToken pobierany podczas logowania do aplikacji. Jeżeli response ma status 200 (dane zostały zedytowane i dodane do bazy) zostaje wywołana metoda pobierająca dane i aktualizowany jest store. Funkcję wywołujemy w odpowiednim miejscu w komponencie. Dodatkowo przekazujemy ją w `mapDispatchToProps`:
```javascript
const mapDispatchToProps = (dispatch) => ({
    editData: ({dane}) => dispatch(editData({dane}))
})
```