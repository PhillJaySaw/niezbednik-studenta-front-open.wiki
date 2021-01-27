Aplikacja wykorzystuje do powiadomień push serwis [Firebase](https://firebase.google.com). Dokładniej mówiąc, korzysta z jednej z funkcjonalności, czyli Cloud Messaging. 

Po zalogowaniu użytkownika, firebase sprawdza czy przeglądarka użytkownika obsługuje PUSH API.

```javascript
if (firebase.messaging.isSupported()) {
  firebase.initializeApp(config);

  messaging = firebase.messaging();
  vapidKey = 'VAPID-KEY';
}
```

Jeżeli przeglądarka obsługuje PUSH API, zostanie wywołana funkcja requestFirebaseNotificationPermission(), która sprawdza czy użytkownik wyraża zgodę na otrzymywanie powiadomień push. Następnie aplikacja wykonuje zapytanie do serwisu Firebase o token dla użytkownika. Po otrzymaniu tokenu, aplikacja wysyła go do backendu, żeby móc otrzymywać powiadomienia push. Gdy backend otrzyma token, aplikacja uruchamia listener onMessageListene(), który nasłuchuje przychodzące powiadomienia z serwisu Firebase. 

onMessageListene() nasłuchuje na powiadomieni przychodzące gdy aplikacja jest uruchomiona. Aby aplikacja odbierała powiadomienia w tle, jest jeszcze uruchamiany serviceWorker, który znajduje się w pliku firebase-messaging-sw.js