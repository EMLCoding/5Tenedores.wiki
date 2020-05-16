Para crear un componente de cargando lo primero que se hará es crear el archivo .js en la carpeta "components" del proyecto.

Una vez creado es necesario importar el componente "ActivityIndicator" de react-native y si queremos incluirlo en un dialog entonces hay que importar "Overlay" de react-native-elements. De esta forma los imports quedarían así:
```javascript
import React from 'react';
import { StyleSheet, View, Text, ActivityIndicator } from 'react-native';
import { Overlay } from 'react-native-elements';
```

Al crear el componente de Loading es necesario que este pueda recibir varios parámetros, por ello hay que usar los "props".

Lo siguiente será establecer la apariencia visual y los estilos:
```javascript
export default function Loading(props) {
    const { isVisible, text } = props;

    return (
        <Overlay 
        isVisible={isVisible}
        windowBackgroundColor="rgba(0, 0, 0, 0.5)"
        overlayBackgroundColor="transparent"
        overlayStyle={styles.overlay}
        >
            <View style={styles.view}>
                <ActivityIndicator size="large" color="#00a680"/>
                {/* Si hay texto muestra la variable "text"*/}
                {text && <Text style={styles.text}>{text}</Text>}
            </View>
        </Overlay>
    )
}

const styles = StyleSheet.create({
    overlay: {
        height: 100,
        width: 200,
        backgroundColor: "#fff",
        borderColor: "#00a680",
        borderWidth: 2,
        borderRadius: 10
    },
    view: {
        flex: 1,
        alignItems: "center",
        justifyContent: "center"
    },
    text: {
        color: "#00a680",
        textTransform: "uppercase",
        marginTop: 10
    }
})
```

Por último solo queda importarlo en el componente que lo va a reenderizar. En el caso de este proyecto es en "Account.js"

```javascript
import Loading from '../../components/Loading';

if(login === null) {
    return (
        <Loading isVisible={true} text="Cargando..."/>
    )
}
```
