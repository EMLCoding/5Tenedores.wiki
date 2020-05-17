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