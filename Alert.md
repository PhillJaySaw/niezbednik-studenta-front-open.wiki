Alery są używane za pomocą pakietu Swal.

## Instalacja pakietu:
npm install sweetalert2

## Używanie pakietu
Aby móc korzystać z pakietu na górze pliku musimy umieścić odpowiednie importy:

```javascript
import Swal from 'sweetalert2';
import 'sweetalert2/src/sweetalert2.scss';
```
Następnie można wywołać odpowiednią funkcję:

```javascript
Swal.fire('Tekst naszego alertu')
```
Jeżeli chcemy aby w alercie widniała ikona należy wywołać funkcję w następujący sposób:

```javascript
Swal.fire({
        icon: 'error',
        text: 'Tekst naszego alertu',
      });
```
Jako `icon` podajemy nazwę naszej ikony. Może być to 'error', 'info', 'success'.