Do pobierania danych z bazy danych używamy Reduxa, dzięki czemu pobrane dane zapisują się w storze. Funkcja pobierająca dane znajduje się w pliku `actions.js` w określonym katalogu w store/reducers.

Przykładowe użycie:
```javascript
fetchData()
```

Funkcja tworzy reduxową akcję wysyłającą metodę GET na odpowiedni endpoint przygotowany przez back-end i zwraca dane, które zwrócił endpoint. Po pomyślnym pobraniu danych reducer w pliku `reducers.js` zapisuje je do odpowiedniej listy.
Funkcję należy wywołać wewnątrz komponentu po jej uprzednim zaimportowaniu.
Korzystamy z funkcji `mapDispatchToProps`, aby przekazać funkcję `fetchData` i z funkcji `mapStateToProps`, aby przekazać pobrane dane, do własności komponentu w którym pobieramy dane (props). 
Jeżeli funkcja przyjmuje parametry to przekazujemy je w `mapDispatchToProps`.

```javascript
const mapStateToProps = (state) => ({
    data: state.data
})

const mapDispatchToProps = (dispatch) => ({
    fetchData: () => dispatch(fetchData())
})
```