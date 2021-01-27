Aplikacja obsługuje język polski oraz angielski dzięki bibliotece [Format.JS](https://formatjs.io/docs/getting-started/installation)


## Pliki z tłumaczeniem

Tłumaczenia treści aplikacji znajdują się w plikach en.json oraz pl.json w folderze src/translation.

Pliki mają następującą forme: 

```json
{
  "ekran.komponent.opis": "Treść",
  "login.login-button": "zaloguj się"
}
```

Id należy dobrać np. dla danego ekranu na którym treść ma być wyświetlana.

## Korzystanie z tłumaczeń w aplikacji

### HOC

Aby wyświetlac treści w komponencie klasowy można korzystać z dwóch przykładowych metod, komponent FormattedMessage lub intl.formatMessage().
Aby używać FormattedMessage musimy je zaimportować z biblioteki react-intl. Aby korzystać formatMessage() musim do naszego HOC przypisać props intl, przy pomocy wrappera injectIntl.

Przykład HOC: 

```javascript
import ReactFrom 'react';
import { injectIntl, FormattedMessage } from 'react-intl';

class Example extends React.Component {
  render() {
    const { intl } = this.props // intl zostaje przypisany do propsów dzięki injectIntl

    return (
      <>
        <FormattedMessage id="login.login-button" /> // id odpowiada kluczowi z pliku z tłumaczeniami
        {intl.formatMessage({ id: "login.login-button" })}
      </>
    )
  }
}

export default injectIntl(Example); // aby skorzytać z formatMessage musimy opakować nasz komponent za pomocą injectIntl
```

Funkcja formatMessage dobrze się sprawdza np. w sytuacji kiedy chcemy nasze tłumaczenie przekazać do propsa komponentu lub przypisać je do zmiennej.

### Functional component

Aby wyświetlić treść tłumaczenia wewnątrz komponentu funkcyjnego możemy skorzystać z hooka useIntl. Możemy również korzystać z komponentu FormattedMessages.

Przykad:

```javascript
import React from 'react'
import {useIntl, FormattedMessage} from 'react-intl'

const FunctionComponent = (props) => {
  const intl = useIntl()
  return (
    <>
      {intl.formatMessage({ id: "login.login-button" })}
      <FormattedMessage id="login.login-button" />
    <>
  )
}

export default FunctionComponent
```

Więcej informacji na temat biblioteki Format.JS można znalesć pod tym [linkiem](https://formatjs.io/docs/react-intl/api).
