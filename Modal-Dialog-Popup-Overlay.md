En React Native los popup se llaman Overlay. Para poder utilizarlo hay que importarlos de react-native-elements. [Enlace a la página web del elemento](https://react-native-elements.github.io/react-native-elements/docs/overlay.html)

Lo primero que hay que hacer es crear el componente que hará de componente genérico para todos los modal de la app. El archivo creado en cuestión es Modal.js

Dentro de este archivo se va a importar el Overlay de react-native-elements y se van a realizar las configuraciones que aparecen en el siguiente código:

```javascript
import React from 'react';
import {StyleSheet} from 'react-native';
import {Overlay} from 'react-native-elements';

export default function Modal(props) {
    // Será el componente padre el que mande si el dialog tiene que mostrarse o no. Por otro lado el children es el contenido que se va a reenderizar dentro del modal
    const{isVisible, setIsVisible, children} = props;

    const closeModal = () => setIsVisible(false)

    return (
        <Overlay
            isVisible={isVisible}
            windowBackgroundColor="rgba(0, 0, 0, .5)"
            overlayBackgroundColor="transparent"
            overlayStyle={styles.overlay}
            /* Cuando se presiona fuera del modal... */
            onBackdropPress={closeModal}
        >
            {/* Lo que recibe este componente como "children" es el renderComponent que envia AccountOptions.js */}
            {children}
        </Overlay>
    )
}

const styles = StyleSheet.create({
    overlay: {
        height: "auto",
        width: "90%",
        backgroundColor: "#fff"
    }
})
```

Una vez configurado el modal en si, hay que importarlo en aquellos componentes desde los cuales se va a lanzar el modal. En el ejemplo se hace desde AccountOptions.js.

Lo primero que hay que hacer es el import
```javascript
import Modal from '../Modal';
```
El componente padre será el encargado de controlar si el modal debe ser visible o no, por ello necesita del siguiente useState:
```javascript
    // Estado para el modal
    const [isVisibleModal, setIsVisibleModal] = useState(false);
```

En este componente hay un ListItem con 3 opciones: Cambiar nombre, cambiar email y cambiar password. Cuando pinchas en una opción se abrirá un modal con el formulario relacionado con la opción. Para poder determinar el formulario que debe reenderizarse se necesita del siguiente useState:
```javascript
    // Para ver que componente de formulario se debe reenderizar
    const [renderComponent, setRenderComponent] = useState(null)
```

Para saber qué formulario se debe mandar se creó una función con un switch para que en función de la opción marcada mande un componente formulario u otro al renderComponent
```javascript
// Funcion que se encarga de indicar al modal el formulario que tiene que mostrar en función de la opción seleccionada del ListItem
    const selectedComponent = (key) => {
        switch(key) {
            case "displayName":
                setRenderComponent(<ChangeDisplayNameForm />)
                setIsVisibleModal(true);
                break;
            case "displayEmail":
                setRenderComponent(<ChangeDisplayEmailForm />)
                setIsVisibleModal(true);
                break;
            case "displayPassword":
                setRenderComponent(<ChangeDisplayPasswordForm />)
                setIsVisibleModal(true);
                break;
            default:
                break;
        }
    }
```

Será la propiedad "children" del modal la que permita reenderizar el contenido. Esta propiedad no actúa como los demás props. Simplemente hay que poner, en el componente padre, entre {}, el contenido que debe reenderizarse como "children" del modal, de la siguiente manera:
```javascript
<View>
   {/* Como el elemento que recibe el Modal.js a traves de "children" no puede ser null entonces hay que reenderizarlo solo cuando no sea null. Esto es una condicion IF dentro del return */}
      {renderComponent && (
           <Modal isVisible={isVisibleModal} setIsVisible={setIsVisibleModal}>
                 <View>
                     {/* Esto es lo que se pasa al "children" que está esperando el componente de Modal */}
                     {renderComponent}
                 </View>
           </Modal>
      )}
</View>
```
