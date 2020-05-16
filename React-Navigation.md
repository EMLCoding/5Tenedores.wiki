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
import React from 'react';
import { createStackNavigator } from '@react-navigation/stack';
import Restaurants from '../screens/Restaurants';

// Se crea el componente Stack
const Stack = createStackNavigator();

export default function RestaurantsStack() {
    return (
        <Stack.Navigator>
            <Stack.Screen 
                /* Este name debe ser único y no es el mismo que el del navigation Tab.screen */
                name="restaurants"
                component={Restaurants}
                options={{title: "Restaurantes"}}
            />
        </Stack.Navigator>
    )
}
```

Y en el Navigation.js quedaría algo como lo siguiente:

```javascript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

import RestaurantsStack from './RestaurantsStack';
import FavoritesStack from './FavoritesStack';
import TopRestaurantsStack from './TopRestaurantsStack';
import SearchStack from './SearchStack'
import AccountStack from './AccountStack';

import { Icon } from 'react-native-elements';

// Se crea el componente de la barra de navegación
const Tab = createBottomTabNavigator();

export default function Navigation() {
    return(
        <NavigationContainer>
            {/* initialRouteName es la pagina inicial de la app */}
            <Tab.Navigator 
                initialRouteName="restaurants" 
                tabBarOptions={{
                    /* Para los colores de la barra de navegacion */
                    inactiveTintColor: "#646464",
                    activeTintColor: "#00a680"
                }}
                screenOptions={({ route }) => ({
                    tabBarIcon: ({ color }) => screenOptions(route, color)
                })}>
                <Tab.Screen 
                /* name -> Es el nombre que se va a utilizar para referenciar a esta navegacion */
                name="restaurants" 
                /* component -> Tiene que ser el stack (conjunto de paginas) de esa sección de la app */
                component={RestaurantsStack} 
                options={{ title: "Restaurantes"}}/>
                <Tab.Screen 
                name="favorites" 
                component={FavoritesStack} 
                options={{ title: "Favoritos"}}/>
                <Tab.Screen 
                name="top-restaurants" 
                component={TopRestaurantsStack} 
                options={{ title: "Top 5"}}/>
                <Tab.Screen 
                name="search" 
                component={SearchStack} 
                options={{ title: "Buscador"}}/>
                <Tab.Screen 
                name="account" 
                component={AccountStack} 
                options={{ title: "Mi cuenta"}}/>
            </Tab.Navigator>
        </NavigationContainer>
    )
}

/* Esta función se utiliza para poner los iconos en cada opción de la barra de navegación */
function screenOptions(route, color) {
    let iconName;

    switch(route.name) {
        case "restaurants":
            iconName = "compass-outline"
            break;
        case "favorites":
            iconName = "heart-outline"
            break;
        case "top-restaurants":
            iconName = "star-outline"
            break;
        case "search":
            iconName = "magnify"
            break;
        case "account":
            iconName = "home-outline"
            break;
    }

    return (
        <Icon type="material-community" name={iconName} size={22} color={color} />
    )
}
```

## Navegación desde un componente a otro (BORRAR ?)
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