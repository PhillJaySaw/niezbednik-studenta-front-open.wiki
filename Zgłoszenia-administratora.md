Powiadomienia mają różne typy, aby można było je rozróżnić w panelu administratora. Typy znajdują się w pliku `helpers/notificationTypes.js`. Jeżeli mamy obsłużyć nowy typ powiadomień to dodajemy go tam. 

Przykładowy zapis typów:
```javascript
export const SUGGESTED_CHANGES = 'SUGGESTED_CHANGES';
```
Jeżeli wyświetlamy powiadomienia to ich widok dostosowujemy do typu powiadomień, ponieważ powiadomienia mają różne dane i treści.

Przykładowe użycie:
```javascript
const notificationsList = notifications.map((element) => {
      if (element.type === notificationTypes.SUGGESTED_CHANGES) {
        return (
          <SuggestedChanges
            key={element.id}
            id={element.id}
            title={element.topic}
            content={element.message}
            type={element.type}
          />
        );
      }
    });
```

Jeżeli piszemy funkcję do obsługi wysyłania zgłoszeń to zawsze musimy wpisywać tam typ zgłoszenia razem z danymi, które będą wysyłane na backend. 

Przykładowe użycie:
```javascript
const data = {
        topic,
        message,
        type: notificationTypes.SUGGESTED_CHANGES,
      };
sendReport(data);
```