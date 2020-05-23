ListItem es un elemento de react-native-elements que permite disponer de una lista de elementos/opciones. [Enlace a la página web del elemento](https://react-native-elements.github.io/react-native-elements/docs/listitem.html)

Para poder usarlo lo primero que hay que hacer es importar el elemento. Lo siguiente será crear un array con los elementos que queremos que aparezcan y por último, en el return para reenderizar en pantalla, hacer un bucle de este array para ir mostrando cada elemento. A continuación va el código utilizado en AccountOptions.js

```javascript
import React from 'react';
import {
    StyleSheet,
    View
} from 'react-native';
import {ListItem} from 'react-native-elements';

export default function AccountOptions() {

    // Array de objetos necesario para el ListItem
    const menuOptions = [
        {
            title: "Cambiar Nombre y Apellidos",
            iconType: "material-community",
            iconNameLeft: "account-circle",
            iconColorLeft: "#ccc",
            iconNameRight: "chevron-right",
            iconColorRight: "#ccc",
            onPress: () => console.log("Change name y apellidos")
        },
        {
            title: "Cambiar email",
            iconType: "material-community",
            iconNameLeft: "at",
            iconColorLeft: "#ccc",
            iconNameRight: "chevron-right",
            iconColorRight: "#ccc",
            onPress: () => console.log("Change email")
        },
        {
            title: "Cambiar contraseña",
            iconType: "material-community",
            iconNameLeft: "lock-reset",
            iconColorLeft: "#ccc",
            iconNameRight: "chevron-right",
            iconColorRight: "#ccc",
            onPress: () => console.log("Change password")
        }
    ]
    return(
        <View>
            {/* Hay que hacer un bucle del array de opciones del menu. Esto hace un bucle de cada elemento del array menuOptions devolviendo el objeto en el que estamos y su indice */}
            {menuOptions.map((menu, index) => (
                <ListItem 
                    key={index} 
                    title={menu.title} 
                    leftIcon={{
                        type: menu.iconType, 
                        name: menu.iconNameLeft, 
                        color: menu.iconColorLeft
                    }}
                    rightIcon={{
                        type: menu.iconType, 
                        name: menu.iconNameRight, 
                        color: menu.iconColorRight
                    }}
                    onPress={menu.onPress}
                    containerStyle={styles.menuItem}
                />
            ))}
        </View>
    )
}

const styles = StyleSheet.create({
    menuItem: {
        borderBottomWidth: 1,
        borderBottomColor: "#e3e3e3"
    }
})
```