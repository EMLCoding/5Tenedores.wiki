Para poder subir datos a la BBDD de firebase es necesario realizar una serie de pasos previos al código:

Lo primero de todo será instalar lo siguiente:
`yarn add base-64@~0.1.0`

Después, en el archivo app.js, es necesario añadir lo siguiente:
```javascript
// Necesario para que no pete al crear los restaurantes
import { decode, encode } from 'base-64';
if (!global.btoa) global.btoa = encode
if (!global.atob) global.atob = decode
```

Con esto ya estaría toda la configuración necesaria. El resto es el código del archivo AddRestaurantForm.js



