Ekran logowania pozwala użytkownikom uzyskać dostęp do serwisu za pomocą swoich danych z USOS'a.
Głównymi częściami logowania to REST API oraz Redux.

## Logowanie

Aby móc się zalogować do serwisu, trzeba użytkownika przekierować do ekranu logowania USOS'a, poprzez link, który jest generowany przez USOS API, oraz zapisać z parametrów tego linku dwa tokeny:

```javascript
export function getLoginLink() {
  return {
    [RSAA]: {
      endpoint: `${endpointUrl}authorization/request-token?oauthCallback=${frontUrl}`,
      method: 'GET',
      types: [REQUEST, RECEIVE, FAILURE],
    },
  };
}
```

W parametrze oauthCallBack przekazujemy użytkownikowi link, na który zostanie przeniesiony po poprawnym zalogowaniu, czyli stronę główną aplikacji. Po poprawnym zalogowaniu, aplikacja wywoła kolejny request aby uzyskać access tokeny, wysyłając tokeny otrzymane przy pierwszym request.

```javascript
export function getAccessToken(token, secretToken, oauthVerifier) {
  return async (dispatch) => {
    const actionRespone = await dispatch(
      createAction({
        endpoint: `${endpointUrl}authorization/access-token?oauthToken=${token}&oauthTokenSecret=${secretToken}&oauthVerifier=${oauthVerifier}`,
        method: 'GET',
        types: [
          types.GET_ACCESS_TOKEN_REQUEST,
          types.GET_ACCESS_TOKEN_SUCCESS,
          types.GET_ACCESS_TOKEN_FAILURE,
        ],
      }),
    ).then(() => {
      dispatch(fetchUserData());
    });

    if (actionRespone.error) {
      throw new Error('Promise flow received actioin error', actionRespone);
    }

    return actionRespone;
  };
}
```

Teraz gdy już mamy właściwe tokeny dla naszego użytkownika, możemy dodatkowo uzyskać jego dane z USOS i zapisać do aplikacji

```javascript
export const fetchUserData = () => {
  return async (dispatch) => {
    const actionResponse = await dispatch(
      createAction({
        endpoint: `${endpointUrl}user/profile`,
        method: 'GET',
        headers: setAuthToken(),
        types: [REQUEST, RECEIVE, FAILURE],
      }),
    );

    if (typeof actionResponse.error !== 'undefined' && actionResponse.error) {
      throw new Error('Promise flow received actioin error', actionResponse);
    }

    return actionResponse;
  };
};
```

## Wylogowanie

Wylogowanie użytkownika polega na wywołaniu request'u do API, wyczyszczeniu aktualnego store i persistStorage, oraz przeniesieniu go do ekranu logowania. 

Request jest wywoływany w komponencie nawigacji: 
```javascript
export function userLogout(oauthToken, oauthTokenSecret) {
  return async (dispatch) => {
    const actionRespone = await dispatch(
      createAction({
        endpoint: `${endpointUrl}authorization/logout?oauthToken=${oauthToken}&oauthTokenSecret=${oauthTokenSecret}`,
        method: 'GET',
        types: [types.USER_LOGOUT_REQUEST, types.USER_LOGOUT_SUCCESS, types.USER_LOGOUT_FAILURE],
      }),
    );

    if (actionRespone.error) {
      throw new Error('Promise flow received actioin error', actionRespone);
    }

    return actionRespone;
  };
}
```

Action type o nazwie 'USER_LOGOUT_SUCCESS', poza dispatchowaniem reducera, również wywołuje akcje usuwania danych z local storage

```javascript

const rootReducer = (state, action) => {
  let newState = state;
  if (action.type === 'USER_LOGOUT_SUCCESS') {
    storage.removeItem('persist:root');
    storage.removeItem('persist:userLogin');

    newState = undefined;
  }

  return appReducer(newState, action);
};
```



