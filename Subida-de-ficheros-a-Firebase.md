Para poder subir ficheros con una aplicación cuyo backend es Firebase es necesario configurar primero el proyecto en Firebase para habilitarlo

## 1. Configuración en Firebase
Lo primero de todo es ir al Storage de nuestro proyecto en Firebase. Hay que darle al botón de "Empezar" y luego a "Siguiente". Hay que elegir la ubicación, preferentemente Europe-west. Una vez creado el Storage se pueden crear carpetas en "Files" donde se van a ir guardando los ficheros. La configuración de las reglas debería ser algo como esto:
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read;
      allow write: if request.auth != null;
    }
  }
}
```
Gracias a esto evitamos que las personas que no estén logueadas puedan subir ficheros.

## 2. Instalaciones necesarias
Para poder acceder a ciertos elementos del móvil, como la cámara o la galería de fotos, es necesario instalar el siguiente paquete en el proyecto:
[Expo Permissions](https://docs.expo.io/versions/latest/sdk/permissions/) -> `yarn add expo-permissions@~8.1.0`

Y para poder acceder a las fotos del móvil para subirlas a Firebase es necesario hacer la siguiente instalación (necesario junto al Expo Permissions):
[Image Picker](https://docs.expo.io/versions/latest/sdk/imagepicker/) -> `yarn add expo-image-picker@~8.1.0`

## 3. Sistema de permisos
Para poder acceder a los elementos del móvil, es necesario configurar el sistema de permisos.
Para Android lo primero que hay que hacer es añadir, en app.json, el siguiente trozo de código (debajo del de iOS):
```json
"android": {
    // "CAMERA_ROLL" es solo para la app en EXPO, los demás son para la APK de Android
    "permissions": ["CAMERA_ROLL", "READ_EXTERNAL_STORAGE", "WRITE_EXTERNAL_STORAGE"]
}
```
Ese permiso permite poder acceder a la cámara y a la galería de fotos en Android.

Lo siguiente será hacer los import necesarios en el componente:
```javascript
// Este es para que salga el dialog de Solicitar permisos de cada OS
import * as Permissions from 'expo-permissions';
// Este para poder acceder a la galería de fotos
import * as ImagePicker from 'expo-image-picker';
```

Después se creará un método que se ejecutará cuando queramos cambiar una imagen (en este caso) y pedirá los permisos al usuario para después poder abrir la galería:
```javascript
const changeAvatar = async () => {
        // Con esto lanzamos el dialog de permitir o denegar los permisos
        const resultPermission = await Permissions.askAsync(Permissions.CAMERA_ROLL)
        const resultPermissionCamera = resultPermission.permissions.cameraRoll.status

        if (resultPermissionCamera === "denied") {
            toastRef.current.show("Es necesario aceptar los permisos de la galería")
        } else {
            // Si se acepta el permiso entonces se lanza la galería del teléfono
            const result = await ImagePicker.launchImageLibraryAsync({
                allowsEditing: true,
                aspect: [4, 3]
            })
        }
    }
```

Por último se creará un método que permita subir la imagen a Firebase:
```javascript
// Función para subir la imagen
    const uploadImage = async (uri) => {
        // Con esto conseguimos todos los datos de una imagen
        const response = await fetch(uri);
        // Con esto recuperamos los datos necesarios para subir la imagen a Firebase
        const blob = await response.blob();

        // Con esto subimos la imagen a firebase
        const ref = firebase.storage().ref().child(`avatar/${userInfo.uid}`)
        // Se hace return para que devuelva una promesa
        return ref.put(blob)
    }
```



