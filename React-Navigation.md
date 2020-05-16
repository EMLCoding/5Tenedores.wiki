Para poder hacer la navegación entre las diferentes páginas/pestañas de nuestra App hay que utilizar la librería de [React Navigation](https://reactnavigation.org/docs/en/getting-started.html)

En este proyecto se utiliza la Versión 5 de React-Native, que es la que hay disponible a fecha del 16/Mayo/2020

## Instalaciones necesarias
Lo primero que hay que realizar es la instalación de los paquetes necesarios, los cuales son:

yarn add @react-navigation/native@~5.1.5

Lo siguiente es instalar las siguientes dependencias:
expo install react-native-gesture-handler@~1.6.0
expo install react-native-reanimated@~1.7.0
expo install react-native-screens@~2.2.0
expo install react-native-safe-area-context@~0.7.3
expo install @react-native-community/masked-view@~0.1.6

Para poder crear los Stacks es necesario instalar lo siguiente:
yarn add @react-navigation/stack@~5.2.10

Para poder crear la barra inferior de navegación:
yarn add @react-navigation/bottom-tabs@~5.2.6

## Configuración de la navegación
En React Native la navegación está formada por dos partes principalmente:

1. Los Stacks
2. El Navigation.js

El archivo Navigation.js es el encargado de almacenar todos los Stacks de la aplicación, y los Stacks son los archivos de ruta que va a tener la aplicación.

Cada pantalla de nuestra aplicación va a estar asociado a un Stack, y cada Stack puede tener una o varias pantallas. Se suelen agrupar por funcionalidades.

De esta forma un ejemplo de un Stack sería:

```javascript
import {createStackNavigator} from 'react-navigation-stack'; // Importación necesaria para crear un Stack
import RestaurantsScreen from '../screens/Restaurants'; // Importación de la parte de la App a la que está vinculado este Stack

// Lo primero es crear la constante que será de tipo createStackNavigator
const RestaurantsScreenStacks = createStackNavigator({
    Restaurants: {
        /* Aquí se indica la pantalla a la que está vinculada el Stack */
        screen: RestaurantsScreen,
        navigationOptions: () => ({
            // Este es el nombre que aparece en la parte superior de la pantalla
            title: "Restaurantes"
        })
    }
})

// Hay que exportarlo para poder usarlo en el Navigation.js
export default RestaurantsScreenStacks;
```

Y en el Navigation.js quedaría algo como lo siguiente:

```javascript
import React from 'react';
import {Icon} from 'react-native-elements';

// Importaciones necesarias para el Navigation
import {createAppContainer} from 'react-navigation';
import {createBottomTabNavigator} from 'react-navigation-tabs'; // Necesario para montar una navegación basada en tabs en la parte inferior de la pantalla

// Importaciones de los Stacks
import RestaurantsScreenStacks from './RestaurantsStacks';

// En esta constante irán todas las rutas de navegación
const NavigationStacks = createBottomTabNavigator(
    {
        // Podemos darle cualquier nombre
        Restaurants: {
            // Aquí se indica el Stack al que está vinculado
            screen: RestaurantsScreenStacks,
            navigationOptions: () => ({
                // El tabBarLabel será el texto que aparecerá en el menú de navegación
                tabBarLabel: "Restaurantes",
                // Y esté será el icono que aparecerá
                tabBarIcon: ({tintColor}) => (
                    <Icon type="material-community" name="compass-outline" size={22} color={tintColor}/>
                )
            })
        }
    },
    // Se puede crear un objeto para indicar otras propiedades
    {
        // Para indicar la página en la que estaremos al abrir la app
        initialRouteName: "Restaurants",
        // Para indicar el orden en el que van a aparecer las páginas
        order: ["Restaurants", "TopLists", "Search", "Account"],
        // Para indicar el color de la página en la que estamos y el color de las páginas en las que no estamos
        tabBarOptions: {
            inactiveTintColor: "#646464",
            activeTintColor: "#00a680"
        }
    }
);

// Por último hay que exportarlo de esta forma para poder llamarlo en el App.js
export default createAppContainer(NavigationStacks);
```

## Navegación desde un componente a otro
En la aplicación se ha utilizado una pantalla de "usuario invitado" para aquel que no ha iniciado sesión. Dentro de esta pantalla existe un botón que te llevará al Login. Para conseguir hacer esta navegación a otro componente/pantalla sin llegar a salir de la pantalla en la que estamos hay que utilizar "withNavigation" de "react-navigation".

Lo primero de todo será crear el nuevo componente, en este caso el del Login (screens/Account/Login.js).

Lo siguiente es crear la nueva ruta. Como esta es una ruta dentro de la sección (del navbar) "Account" se crea en el componente "AccountStacks.js".
```javascript
import LoginScreen from '../screens/Account/Login';

const AccountScreeStacks = createStackNavigator({
    MyAccount: {
        screen: MyAccountScreen,
        navigationOptions: () => ({
            title: "Mi cuenta"
        })
    },
    // Se crea esta ruta para poder viajar a ella desde la sección de Account
    Login:{
        screen: LoginScreen,
        navigationOptions: () => ({
            title: "Login"
        })
    }
})
```

Lo siguiente es configurar el componente que queremos que nos redireccione a este nuevo componente/pantalla. En este caso es "UserGuest.js". Dentro de esta última parte hay que seguir los siguientes pasos:

1. Importar "withNavigation":
```javascript
// Esto nos permite redireccionar a otro componente/pantalla dentro de este mismo Stack de rutas (AccountStacks.js)
import {withNavigation} from 'react-navigation';
```
2. Cambiar el "export default". Antes era así:
```javascript
export default function UserGuest() {
    return (
        <ScrollView style={styles.viewBody} centerContent={true}>
            <Image source={require("../../../assets/img/user-guest.jpg")} style={styles.image} resizeMode="contain"/>
            <Text style={styles.title}>Consulta tu perfil de 5 Tenedores</Text>
            <Text style={styles.description}>
                ¿Cómo describirías tu mejor restaurante? Busca y visualiza los mejores restaurantes de una forma sencilla, vota cual te ha gustado más y 
                comenta cómo ha sido tu experiencia?
            </Text>
            <View style={styles.viewBtn}>
                <Button buttonStyle={styles.btnStyle} containerStyle={styles.btnContainer} title="Ver tu perfil" onPress={() => console.log('Hola mundo')}/>
            </View>es
        </ScrollView>
    )
}
```
Y ahora pasará a ser así:
```javascript
// Para que funcione el withNavigation es necesario quitar el antiguo "export default" y añadirle los "props". Estos "props" vienen automáticamente gracias al withNavigation
function UserGuest(props) {
    // Esta es la propiedad que se necesita para redireccionar
    const {navigation} = props;
    return (
        <ScrollView style={styles.viewBody} centerContent={true}>
            <Image source={require("../../../assets/img/user-guest.jpg")} style={styles.image} resizeMode="contain"/>
            <Text style={styles.title}>Consulta tu perfil de 5 Tenedores</Text>
            <Text style={styles.description}>
                ¿Cómo describirías tu mejor restaurante? Busca y visualiza los mejores restaurantes de una forma sencilla, vota cual te ha gustado más y 
                comenta cómo ha sido tu experiencia?
            </Text>
            <View style={styles.viewBtn}>
                {/* Ahora el botón utilizará una de las props de withNavigation para redireccionar al Login. 
                El nombre "Login" es el que se le ha puesto a la ruta del AccountScreeStacks (AccountStacks.js)  */}
                <Button buttonStyle={styles.btnStyle} containerStyle={styles.btnContainer} title="Ver tu perfil" onPress={() => navigation.navigate("Login")}/>
            </View>
        </ScrollView>
    )
}
// Esto es lo que otorga las propiedades de "withNavigation" al componente
export default withNavigation(UserGuest);
```

**Nota:** hay casos en los que no es necesario importar el "withNavigation". Cuando el componente en el que estamos es uno de los que hace referencia a algún Stack de nuestro navigation, entonces se pueden añadir los "props" sin necesidad de importar el withNavigation.

Por ejemplo en Login.js se hace de esta manera, ya que es uno de los Stack de AccountStacks.

```javascript
/* import {withNavigation} from 'react-navigation'; No es necesario en este caso*/

// Como este componente es uno de los "principales" de un Stack de navigation, los props de "withNavigation" ya vienen precargados
export default function Login(props) {
    const {navigation} = props;
    ------
}
```