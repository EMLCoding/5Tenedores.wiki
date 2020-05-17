## Definición
Las ventanas modales, también conocidos como popups, se llaman Toast en React.

## Uso
Lo primero de todo es añadir el paquete necesario. Para este proyecto se ha utilizado el siguiente paquete [Easy Toast](https://classic.yarnpkg.com/en/package/react-native-easy-toast) -> `yarn add react-native-easy-toast@~1.2.0`

Una vez añadido al proyecto desde Visual Code hay que pasar al código.

Al principio del proyecto los Toast se han utilizado para indicar algún error a la hora de registrar un nuevo usuario, así que se va a usar este caso de ejemplo.

El proceso de registrar un nuevo usuario cuenta con dos componentes: Register.js(componente padre) y RegisterForm.js(componente hijo).

**Componente padre:**

Lo primero de todo es hacer el import
```javascript
import Toast from 'react-native-easy-toast';
```

Lo siguiente es importar useRef. useRef se utilizar para que desde otro componente se pueda hacer referencia a un elemento del componente en el que lo implantamos. En este caso el componente hijo va a hacer referencia al Toast, por lo que hay que usar useRef.
```javascript
import React, {useRef} from 'react';

export default function Register() {
    /* Para hacer una referencia de un elemento hay que utilizar useRef */
    const toastRef = useRef();
    ------
}
```

Y por último incorporar el elemento Toast en el return del componente y pasarle la referencia por los props al RegisterForm.
```javascript
return(
        <KeyboardAwareScrollView>
            <Image source={require("../../../assets/img/5-tenedores-letras-icono-logo.png")} style={styles.logo} resizeMode="contain"/>
            <View style={styles.viewForm}>
                {/* Le pasamos por los props la referencia al Toast */}
                <RegisterForm toastRef={toastRef}/>
            </View>
            {/* Es necesario utilizar useRef ya que se va a hacer referencia a este elemento desde otro componente (RegisterForm.js) */}
            <Toast ref={toastRef} position="center" opacity={0.5}/>
        </KeyboardAwareScrollView>
)
```

**Componente hijo**
En el componente hijo lo que hay que hacer es coger la referencia desde el props y pasarle el texto que deseamos en el momento indicado
```javascript
    const onSubmit = () => {
        if(isEmpty(formData.email) || isEmpty(formData.password) || isEmpty(formData.repeatPassword)) {
            toastRef.current.show("Todos los campos son obligatorios")
        } else if(!validateEmail(formData.email)) {
            toastRef.current.show("Email no valido")
        } else if(formData.password !== formData.repeatPassword){
            toastRef.current.show("Las contraseñas deben ser iguales")
        } else if(size(formData.password) < 6) {
            toastRef.current.show("La contraseña debe tener más de 6 caracteres")
        } else {

        }
    }
```


