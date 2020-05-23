El elemento Alert de react-native permite mostrar por pantalla el popup de aviso del SO en el que estamos. Este popup está formado por un título, un mensaje y dos botones : Cancelar o Aceptar. 

De esta forma con este popup podemos realizar acciones en función de lo necesitado. En el ejemplo se utiliza para aceptar si se quiere eliminar un imagen o no.

Lo primero de todo es hacer el import de react-native:
```javascript
import {Alert} from 'react-native';
```

En este ejemplo se ha utilizado dentro de la función que se ejecuta cuando pulsamos sobre una imagen para borrarla:

```javascript
const removeImage = (image) => {
        const arrayImages = imageSelected

        Alert.alert(
            "Eliminar Imagen",
            "¿Estás seguro de que quieres eliminar la imagen?",
            [
                {
                    text: "Cancelar",
                    style: "cancel"
                },
                {
                    text: "Eliminar",
                    onPress: () => {
                        setImageSelected(
                            /* Salva todos los elementos del array que no coincidan con el indicado */
                            filter(arrayImages, (imageUrl) => imageUrl !== image)
                        )
                    }
                }
            ],
            {cancelable: false}
        )
    }
```

