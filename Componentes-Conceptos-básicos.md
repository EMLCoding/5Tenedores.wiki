## Descripción
React-Native es un framework de JavaScript orientado a Componentes. Estos componentes son, básicamente, elementos que tiene la aplicación, como puede ser un menú, un formulario, un listado, etc.

## Creación de un componente básico
Al crear un componente hay una importación que es obligatoria de hacer y otra que será obligatoria en el 99% de los casos:

 `import React from 'react`

 `import { elementos que se vayan a utilizar} from 'react-native`

Los componentes se crean en un archivo único para dicho componente, pero para que aparezcan en la pantalla tienen que llamarse desde el archivo App.js . Para que esto sea posible hay que exportar el componente:

```javascript
  // Componente básico de prueba
  import React from 'react'; // Importacion obligatoria

  import {
      View, 
      Text
  } from 'react-native'; // Importaciones de los elementos de React Native

   export default function Loading() {
      return (
          <View>
              <Text>Loading</Text>
          </View>
      )
  }
```

Para poder utilizar el componente creado y que sea visible en la App hay que importarlo en el archivo App.js

`import Loading from './Loading;`

Y después añadirlo dentro del return() de App.js

```javascript
export default function App() {
  return (
    <View style={styles.container}>
      <Text>Open up App.js to start working on your app!</Text>
      {/* Y aquí dentro se utiliza el componente */}
      <Loading />
    </View>
  );
}
```

## Uso de datos dinámicos (PROPS)
Los componentes que se crean pueden recibir parámetros de entrada que se envían desde el componente donde se llama. Por ejemplo en el componente Loading. Para habilitar este componente para que reciba parámetros hay que utilizar la palabra reservada "props" al hacer el Export:

```javascript
export default function Loading(props) {
    // Aquí se irá escribiendo la lógica que debe realizar el componente
    console.log(props);

    return (
        // Aquí dentro irá todo el código de los elementos que deben aparecer en pantalla
        <View>
            <Text>Cargando...</Text>
        </View>
    )
}
```

Y ahora en la llamada al componente Loading se puede escribir aquel dato que se desea mandar:

```javascript
{/* Como el componente Loading permite la entrada de parámetros, desde aquí podemos enviarle cualquier cosa */}
<Loading texto="Restaurantes"/>
```

Por último, para que se puede renderizar el dato que se envía a través de "props" y se vea por pantalla hay que hacer la destructuración del dato:

```javascript
export default function Loading(props) {

    // A continuación se va a hacer "destructuring" que consiste en sacar los valores de un variable sin tener que   crear nuevas variables donde almacenar el dato
    const { texto } = props // Entre llaves hay que indicar los elementos que se quieren coger de props

    return (
        <View>
            {/* Entre llaves indicamos la propiedad de props que queremos utilizar */}
            <Text>Cargando {texto}...</Text>
        </View>
    )
}
```

## Estados (useState)
Con los Estados se puede tener un valor que se guarda en el componente el cual irá cambiando en función de las condiciones que indiquemos. La principal utilidad de los Estados es que si la variable del Estado sufre algún cambio SOLO se va a actualizar el componente anclado al estado y no toda la App.

Para utilizar esta funcionalidad lo primero que hay que hacer es importar el useState:

`import {useState} from 'react';`

Para la creación de un Estado:

```javascript
  /* Creación de un Estado  => const [variable, función que modifica la variable] = useState(valor por defecto de la variable) */
  const [isLoading, setIsLoading] = useState(true);
```

Cuando se quiera cambiar el valor de la variable del Estado solo hay que llamar a su método e indicar el nuevo valor que va a tomar.

A continuación se ve un ejemplo de un botón que cambia el valor del Estado y permite renderizar o no el elemento Loading:

```javascript
{/* Para tener una condición IF que permita indicar si algo debe ser renderizado o no... */}
      {isLoading === true && (
        <Loading texto="cuando isLoading = true"/>
      )}
      {/* Elemento de botón. title = label del boton; onPress = acción al pulsar el botón */}
      <Button title="Actualizar Estado" onPress={() => setIsLoading(!isLoading)}/>
```

## Efectos (useEffect)
useEffect contiene un trozo de código que se va a ejecutar cuando el componente se crea, es decir, cada vez que consigamos que aparezca en la pantalla, y también, si se desea, cuando se actualiza un estado/variable

Lo primero de todo es importarlo

`import {useEffect} from 'react';`

Y para crear el useEffect se escribe el siguiente código, por ejemplo. En este ejemplo se indica que se va a actualizar cuando isLoading se actualice también:

```javascript
  useEffect(() => {
    /* Este será el trozo de código que se ejecutará cada vez que se crea el componente y cada vez que cambia el valor de isLoading */
    console.log("Se ha ejecuta el useEffect. El valor de isLoading es ", isLoading)
  }, [isLoading])
```

## Paquete para evitar que el teclado tape los campos de un formulario
El paquete que se va a utilizar es el siguiente: https://yarnpkg.com/package/react-native-keyboard-aware-scroll-view
El comando utilizado para instalarlo ha sido: `yarn add react-native-keyboard-aware-scroll-view@~0.9.1`

En el componente donde tengamos el formulario hay que importarlo y lo que sería la View ahora será KeyboardAwareScrollView:
```javascript
import React from 'react';
import { StyleSheet, View, Text, Image } from 'react-native';
import { KeyboardAwareScrollView } from 'react-native-keyboard-aware-scroll-view';

import RegisterForm from '../../components/Account/RegisterForm';

export default function Register() {
    return (
        <KeyboardAwareScrollView>
            <Image 
                source={require("../../../assets/img/5-tenedores-letras-icono-logo.png")}
                resizeMode="contain"
                style={styles.logo}
            />
        
            <View style={styles.viewForm}>
                <RegisterForm />
            </View>
        </KeyboardAwareScrollView>
    )
}
```



Enlace a documentación extra: [ReactJs](https://es.reactjs.org/docs/hooks-state.html)