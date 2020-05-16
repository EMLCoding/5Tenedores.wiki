Para tener una BBDD y un servicio Back-End ya montado se ha utilizado en este proyecto [Firebase](https://console.firebase.google.com/u/0/?hl=es)

## Configuración Inicial

Lo primero que hay que hacer es crear el proyecto de Firebase.

Lo siguiente será instalar el paquete de firebase:
`yarn add firebase@~7.9.0`

Cuando se haya instalado se va a crear un archivo de configuración de Firebase (FireBase.js), con el siguiente código:

```javascript
import firebase from 'firebase/app';

// Código sacado de la config del proyecto firebase
const FirebaseConfig = {
    apiKey: "AIzaSyAlH87USyhBvrWMoietx5x-983w5Y_ri0I",
    authDomain: "tenedores-e6fcf.firebaseapp.com",
    databaseURL: "https://tenedores-e6fcf.firebaseio.com",
    projectId: "tenedores-e6fcf",
    storageBucket: "tenedores-e6fcf.appspot.com",
    messagingSenderId: "328206384583",
    appId: "1:328206384583:web:6ef5041231f5ef7c13ede2"
};

export const firebaseApp = firebase.initializeApp(FirebaseConfig);
```
Y por último se importa en App.js

```javascript
// Importamos el archivo de Firebase
import {firebaseApp} from './app/utils/firebase';
```
