Para poder hacer la navegación entre las diferentes páginas/pestañas de nuestra App hay que utilizar la librería de [React Navigation](https://reactnavigation.org/docs/en/getting-started.html)

En este proyecto se utiliza la Versión 5 de React-Native, que es la que hay disponible a fecha del 16/Mayo/2020

## Instalaciones necesarias
Lo primero que hay que realizar es la instalación de los paquetes necesarios, los cuales son:

yarn add @react-navigation/native@~5.1.5

Lo siguiente es instalar las siguientes dependencias:
* expo install react-native-gesture-handler@~1.6.0
* expo install react-native-reanimated@~1.7.0
* expo install react-native-screens@~2.2.0
* expo install react-native-safe-area-context@~0.7.3
* expo install @react-native-community/masked-view@~0.1.6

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

## Navegación desde un componente a otro
Para poder navegar entre componentes de una misma sección de la app es necesario hacer dos cosas:
1. Crear el stack de ese componente
2. Utilizar useNavigation en el componente desde el que viajaremos al nuevo componente

Para crear el stack habrá que ir al archivo de la sección que queramos, por ejemplo AccountStack.js, y añadir un nuevo stack. Para este caso quedaría así:
```javascript
<Stack.Navigator>
            <Stack.Screen 
                /* Este name debe ser único y no es el mismo que el del navigation Tab.screen */
                name="account"
                component={Account}
                options={{title: "Mi cuenta"}}
            />
            <Stack.Screen 
                name="login"
                component={Login}
                options={{title: "Iniciar sesión"}}
            />
            <Stack.Screen 
                name="register"
                component={Register}
                options={{title: "Nuevo usuario"}}
            />
        </Stack.Navigator>
```

Luego si queremos tener, por ejemplo, un botón que nos lleve al stack de "register" habrá que usar useNavigation: 
```javascript
import { useNavigation } from '@react-navigation/native';
```

Luego se crearía la constante y el evento onPress viajaría a ese stack: 
```javascript
const navigation = useNavigation();

    return(
        <Text style={styles.textRegister}>
            ¿Aún no tienes una cuenta?{" "}
            <Text style={styles.btnRegister} onPress={() => navigation.navigate("register")}>
                Regístrate
            </Text>
        </Text>
    )
```
 
