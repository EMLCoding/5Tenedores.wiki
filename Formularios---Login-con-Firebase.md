## Evitar ocultar el input con el teclado
Existe una funcionalidad que permite que la pantalla se ajuste de tal forma que el teclado no tape el campo del input donde se va a escribir.

Esta funcionalidad se llamada "Keyboard aware scrollview". Para utilizarla hay que realizar los siguientes pasos:

1. Instalar el paquete: `yarn add react-native-keyboard-aware-scrollview`

2. Importar el paquete en el archivo donde se vaya a utilizar:
```javascript
// Paquete necesario para que el teclado de la pantalla no oculte el campo input en el que se va a escribir
import {KeyboardAwareScrollView} from 'react-native-keyboard-aware-scrollview'
```

## Uso de validaciones
En el proyecto se ha creado un archivo de validaciones que se van a utilizar en los formularios. Básicamente consiste en una serie de reglas que habrá que definir según las necesidades y que posteriormente será importadas en el componente y en el input deseado.

Se ha creado un archivo validation.js que tiene, entre otros, esta regla para validar los e-mail:

```javascript
// Validación para los input de email
export function validateEmail(email) {
    const re = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
    return re.test(String(email).toLocaleLowerCase());
}
```

Lo siguiente será importarlo en el componente deseado, por ejemplo RegisterForm.js y utilizarlo como si fuera un método al que hay que pasarle el email(string):

```javascript
import {validateEmail} from '../../utils/Validation';

// Validador de email
if (!validateEmail(email)) {
   console.log('El email no es correcto')
}
```

## Crear componente de formulario
Para crear un formulario lo primero que se ha hecho es importar una serie de elementos que van a facilitar el uso del formulario, propios de react-native-elements: 
```javascript
import {Input, Icon, Button} from 'react-native-elements';
```

Lo siguiente será una serie de métodos y apariencia visual acorde a lo deseado. Aquí un ejemplo de un formulario:
```javascript
export default function RegisterForm(props) {
    const {toastRef} = props;

    const [showPassword, setShowPassword] = useState(false)
    const [showPassword2, setShowPassword2] = useState(false)
    const [formData, setFormData] = useState(defaultFormValue())

    const navigation = useNavigation();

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
            firebase.auth().createUserWithEmailAndPassword(formData.email, formData.password).then(response => {
                navigation.navigate("account");
            }).catch(( ) => {
                toastRef.current.show("El email ya está en uso. Pruebe de nuevo")
            })
        }
    }

    const onChange = (e, type) => {
        /* "...formData" es para traer el valor que tuviera el objeto formData, y asi no sobreescribirlo con el nuevo valor, sino añadirlo */
        setFormData({ ...formData, [type]: e.nativeEvent.text })
    }

    return (
        <View style={styles.formContainer}>
            <Input 
                placeholder="Correo electrónico"
                containerStyle={styles.inputForm}
                onChange={e => onChange(e, "email")}
                rightIcon={
                    <Icon 
                        type="material-community"
                        name="at"
                        iconStyle={styles.iconRight}
                    />
                }
            />
            <Input 
                placeholder="Contraseña"
                containerStyle={styles.inputForm}
                onChange={e => onChange(e, "password")}
                password={true}
                secureTextEntry={showPassword ? false : true}
                rightIcon={
                    <Icon 
                        type="material-community"
                        name={showPassword ? "eye-off-outline" : "eye-outline"}
                        iconStyle={styles.iconRight}
                        onPress={() => setShowPassword(!showPassword)}
                    />
                }
            />
            <Input 
                placeholder="Repetir contraseña"
                containerStyle={styles.inputForm}
                onChange={e => onChange(e, "repeatPassword")}
                password={true}
                secureTextEntry={showPassword2 ? false : true}
                rightIcon={
                    <Icon 
                        type="material-community"
                        name={showPassword2 ? "eye-off-outline" : "eye-outline"}
                        iconStyle={styles.iconRight}
                        onPress={() => setShowPassword2(!showPassword2)}
                    />
                }
            />
            <Button 
                title="Unirse"
                containerStyle={styles.btnContainerRegister}
                buttonStyle={styles.btnRegister}
                onPress={onSubmit}
            />
        </View>
    )
}

function defaultFormValue() {
    return{
        email: "",
        password: "",
        repeatPassword: ""
    }
}
```

## Permitir Crear usuarios con Firebase
En caso de que el Back de nuestro proyecto sea con Firebase, como es el caso de este proyecto, hay que realizar antes de nada una serie de configuraciones en Firebase para poder hacer un Login desde nuestra App con los datos guardados en Firebase.

1. Abrir nuestro proyecto en Firebase e ir a "Authentication"
2. Pulsar en "Configura el método de inicio de sesión"
3. Elegimos el método deseado para hacer Login y pulsando en el icono del lápiz se abrirá un dialog donde hay que habilitar la primera opción.

Lo siguiente que queda es en el código.

En el archivo de RegisterForm.js, que es el utilizado un poco más arriba en esta página, habría que hacer una serie de cambios. 

El primero de todos es hacer el import de Firebase
```javascript
import * as firebase from 'firebase'; // Necesario para el envío de datos a Firebase
``` 

En el método submit del botón crear usuario hay que añadir, una vez pasadas todas las validaciones, el siguiente método:
```javascript
firebase.auth().createUserWithEmailAndPassword(formData.email, formData.password).then(response => {
                navigation.navigate("account");
            }).catch(( ) => {
                toastRef.current.show("El email ya está en uso. Pruebe de nuevo")
            })
```
Con esto crearemos el usuario y nos llevará al stack de account el cual se encarga de mostrar la página de usuario loqueado o la página de crear usuario dependiendo si hay un usuario loqueado o no.

## Login
Para poder iniciar sesión se ha creado el componente LoginForm.js, que es prácticamente igual que el de registro, con la diferencia de que utiliza el método de firebase para iniciar sesión:
```javascript
export default function LoginForm(props){
    const {toastRef} = props

    const [showPassword, setShowPassword] = useState(false)
    const [formData, setFormData] = useState(defaultFormValue())
    const [loading, setLoading] = useState(false)

    const navigation = useNavigation();

    const onChange = (e, type) => {
        setFormData({...formData, [type]: e.nativeEvent.text})
    }

    const onSubmit = () => {
        if(isEmpty(formData.email) || isEmpty(formData.password)) {
            toastRef.current.show("Todos los campos son obligatorios")
        } else if(!validateEmail(formData.email)) {
            toastRef.current.show("No existe un usuario con ese correo electrónico")
        } else {
            setLoading(true)
            firebase.auth().signInWithEmailAndPassword(formData.email, formData.password).then(() => {
                setLoading(false)
                navigation.navigate("account")
            }).catch(() => {
                setLoading(false)
                toastRef.current.show("Email o contraseña incorrectas")
            })
        }
    }

    return (
        <View style={styles.formContainer}>
            <Input 
                placeholder="Correo electrónico"
                containerStyle={styles.inputForm}
                onChange={e => onChange(e, "email")}
                rightIcon={
                    <Icon 
                        type="material-community"
                        name="at"
                        iconStyle={styles.iconRight}
                    />
                }
            />
            <Input 
                placeholder="Contraseña"
                containerStyle={styles.inputForm}
                onChange={e => onChange(e, "password")}
                password={true}
                secureTextEntry={showPassword ? false : true}
                rightIcon={
                    <Icon 
                        type="material-community"
                        name={showPassword ? "eye-off-outline" : "eye-outline"}
                        iconStyle={styles.iconRight}
                        onPress={() => setShowPassword(!showPassword)}
                    />
                }
            />
            <Button 
                title="Iniciar sesión"
                containerStyle={styles.btnContainerLogin}
                buttonStyle={styles.btnLogin}
                onPress={onSubmit}
            />
            <Loading isVisible={loading} text="Iniciando sesión"/>
        </View>
    )
}

function defaultFormValue() {
    return{
        email: "",
        password: ""
    }
}
```

## Login con Facebook
Lo primero es instalar el siguiente paquete:
`yarn add expo-facebook@~8.1.0`

Lo siguiente será crear una cuenta de Facebook Developers con la cuenta de Facebook:
![https://developers.facebook.com](Facebook Developers)

Una vez creado, en "Mis aplicaciones" le daremos a "Crear una aplicación". Cuando ya esté creado le damos a Configuración -> Información básica. Abajo del todo le damos a "+ Añadir plataforma"

Para iOS hay que añadir "host.exp.Exponent" en el Bundle ID.
Para Android hay que añadir "rRw++LUjmZZ+58EbN5DVhGAnkX4=" en Key Hashes.

En Roles -> Usuarios de prueba hay que editar el usuario que está y cambiarle el nombre y la contraseña.

Después de esto hay que habilitar el login por Facebook en firebase.

Por último queda pasar al código.
Se ha creado un archivo social.js donde guardar algunos datos necesarios para el login de Facebook. Y se ha creado el componente LoginFacebook.js con el siguiente código:
```javascript
import React, {useState} from 'react';
import { SocialIcon } from 'react-native-elements';
import * as firebase from 'firebase';
import * as Facebook from 'expo-facebook';
import {useNavigation} from '@react-navigation/native';

import {FacebookApi} from '../../utils/social';
import Loading from '../Loading'

export default function LoginFacebook(props) {
    const {toastRef} = props

    const navigation = useNavigation();

    const [loading, setLoading] = useState(false)

    /* Es necesario que sea asíncrona por la documentación de Facebook */
    const login = async () => {
        await Facebook.initializeAsync(FacebookApi.application_id);

        const {type, token} = await Facebook.logInWithReadPermissionsAsync({
            permissions: FacebookApi.permissions
        })

        if(type === "success") {
            setLoading(true)
            const credentials = firebase.auth().FacebookAuthProvider.credential(token);
            firebase.auth().signInWithCredential(credentials).then(() => {
                setLoading(false)
                navigation.navigate("account")
            }).catch(() => {
                setLoading(false)
                toastRef.current.show("Credenciales incorrectas")
            })
        } else if(type === "cancel") {
            toastRef.current.show("Inicio de sesión cancelado")
        } else {
            toastRef.current.show("Error desconocido. Inténtelo más tarde")
        }
    }

    return (
        <>
            <SocialIcon 
                title="Iniciar sesión con Facebook"
                button
                type="facebook"
                onPress={login}
            />
            <Loading isVisible={loading} text="Iniciando sesión"/>
        </>
    )
}
```

## Cerrar sesión de un usuario logueado
Para cerrar sesión de un usuario loqueado en nuestra app y registrado gracias a Firebase es tan fácil como hacer un botón con el siguiente método:

```javascript
{/* Botón para cerrar sesión, utilizando Firebase como Back */}
<Button title="Cerrar sesión" onPress={() => firebase.auth().signOut()}/>
```
Este botón se ha creado en UserLoggued.js
