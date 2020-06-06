Aunque con React y Firebase podemos hacer directamente consultas SQL, existe un componente que nos permite escribir código SQL directamente para mandárselo a Firebase. Esto se utiliza en la búsqueda de la APP.

Lo primero será instalar lo siguiente:
`yarn add firesql@~2.0.2`

Una vez instalado hay que importarlo en el componente donde queramos utilizarlo:

```javascript
import {FireSQL} from 'firesql';

import firebase from 'firebase/app';

/* Hay que inicializar así el fireSQL */
const fireSQL = new FireSQL(firebase.firestore(), {includeId: "id"})
```

Como se quiere que el buscador vaya buscando cada vez que se escribe algo hay que poner la consulta dentro de un useEffect: 

```javascript
useEffect(() => {
        if(search) {
            fireSQL.query(`SELECT * FROM restaurants WHERE name LIKE '${search}%'`).then((response) => {
                setRestaurants(response)
            })
        }
    }, [search])
```

