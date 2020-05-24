Existe un paquete que permite mostrar en pantalla un mapa (Google maps si es Android, Apple Maps si es iOS) y otro que permite coger la localización del usuario.

[MapView](https://docs.expo.io/versions/latest/sdk/map-view/)

[Location](https://docs.expo.io/versions/latest/sdk/location/)

Lo primero de todo será instalar ambos paquetes en nuestro proyecto:
`expo install react-native-maps@~0.26.1`
`expo install expo-location@~8.1.0`

Una vez instalado todo habrá que hacer los import en el componente en el que se vaya a utilizar. En el ejemplo se muestra el componente "AddRestaurantForm.js". Como el mapa se va a mostrar en un dialog es necesario importar también el Modal.

```javascript
import MapView from 'react-native-maps';
import * as Location from 'expo-location';
import Modal from '../Modal';
```

Van a ser necesario añadir los siguientes useState en el componente AddRestaurantForm.js:
```javascript
const [isVisibleMap, setIsVisibleMap] = useState(false)
const [locationRestaurant, setLocationRestaurant] = useState(null)
```

Y añadir el componente Map en el return() del componente AddRestaurantForm:
```javascript
<Map isVisibleMap={isVisibleMap} setIsVisibleMap={setIsVisibleMap} setLocationRestaurant={setLocationRestaurant} toastRef={toastRef}/>
```

Una vez hecho esto todo lo que queda es rellenar el código del componente MapView.

Para ello vamos a crear una function llamada "Map" que es la que se ha inyectado en el return del componente padre.

```javascript
function Map(props) {
    const { isVisibleMap, setIsVisibleMap, setLocationRestaurant, toastRef } = props
    
    const [location, setLocation] = useState(null)

    useEffect(() => {
        /* Función asíncrona (el async), anónima (los primeros "()") y autoejecutable (los segundos "()") */
        (async () => {
            const resultPermissions = await Permissions.askAsync(
                Permissions.LOCATION
            )

            const statusPermissions = resultPermissions.permissions.location.status

            if (statusPermissions !== "granted") {
                toastRef.current.show("Se han cancelado los permisos necesarios para acceder a la localización")
            } else {
                const loc = await Location.getCurrentPositionAsync({})
                setLocation({
                    latitude: loc.coords.latitude,
                    longitude: loc.coords.longitude,
                    latitudeDelta: 0.001,
                    longitudeDelta: 0.001
                })
            }
        })()
    }, [])

    const confirmLocation = () => {
        setLocationRestaurant(location)
        toastRef.current.show("Localización guardada correctamente")
        setIsVisibleMap(false)
    }

    return (
        <Modal isVisible={isVisibleMap} setIsVisible={setIsVisibleMap}>
            <View>
                {location && (
                    <MapView
                        style={styles.mapStyle}
                        initialRegion={location}
                        showsUserLocation={true}
                        onRegionChange={(region) => setLocation(region)}
                    >
                        <MapView.Marker 
                            coordinate={{
                                latitude: location.latitude,
                                longitude: location.longitude
                            }}
                            draggable
                        />
                    </MapView>
                )}
                <View style={styles.viewMapBtn}>
                    <Button 
                        title="Guardar"
                        containerStyle={styles.viewMapBtnContainerSave}
                        buttonStyle={styles.viewMapBtnSave}
                        onPress={confirmLocation}
                    />
                    <Button 
                        title="Cancelar" 
                        containerStyle={styles.viewMapBtnContainerCancel}
                        buttonStyle={styles.viewMapBtnCancel}
                        onPress={() => setIsVisibleMap(false)}
                    />
                </View>
            </View>
        </Modal>
    )
}
```

Los estilos utilizados son:
```javascript
mapStyle: {
        width: "100%",
        height: 550
    },
    viewMapBtn: {
        flexDirection: "row",
        justifyContent: "center",
        marginTop: 10
    },
    viewMapBtnContainerCancel: {
        paddingLeft: 5,
        width: 150
    },
    viewMapBtnCancel: {
        backgroundColor: "#a60d0d"
    },
    viewMapBtnContainerSave: {
        paddingRight: 5,
        width: 150
    },
    viewMapBtnSave: {
        backgroundColor: "#00a680"
    }
```

NOTA: Para que los permisos de localización funcionen en Android es necesario añadir el permiso de Location junto al de la Camara en app.json:
```javascript
"android": {
  "permissions": ["CAMERA_ROLL", "READ_EXTERNAL_STORAGE", "WRITE_EXTERNAL_STORAGE", "LOCATION", "ACCESS_COARSE_LOCATION", "ACCESS_FINE_LOCATION"]
}
```

## Configuración de Google Maps (para Android solo)
Para que la aplicación en Android pueda utilizar los servicios de Google Maps es necesario realizar las siguientes configuraciones:
1. Ir a la página de [Google API Manager](https://console.developers.google.com/apis/dashboard?project=tenedores-e6fcf)
2. Elegir el proyecto de la app. Estos proyectos se generan automáticamente al usar Firebase
3. Le damos al botón "+ Habilitar Apis y Servicios"
4. Elegimos Maps SDK for Android
5. Le damos a "Habilitar"
6. El siguiente paso será ir a las [Credenciales](https://console.developers.google.com/apis/credentials?project=tenedores-e6fcf&folder=&organizationId=)
7. Y darle a "+ Crear Credenciales" -> "Clave de API"
8. Copiamos la clave key
9. Restringir Clave
10. En la página que se abre hay que elegir el radio button que pone: Aplicaciones de Android
11. Le damos a "Añadir nuevo elemento"
12. Ponemos el nombre del paquete que es el mismo que debe estar puesto, si no está hay que ponerlo, en app.json -> "android" -> "package"
13. Para la Huella digital es necesario ejecutar `expo fetch:android:hashes` en la terminal del proyecto. (Antes de esto habría que haber generado una apk con "expo build:android"). Esto dará varios códigos. Todos ellos hay que guardarlos, pero el que hay que poner en la huella digital es el "Google Certificate Fingerprint". Y por último le damos a "Guardar"
14. En el app.json hay que añadir lo siguiente, dentro de "android":
```json
"config": {
   "googleMaps": {
       "apiKey": "AIzaSyCp-BUoX8B8699rkbnb2P2CK4gXSeesVcc"
   }
},
```
El apiKey hay que cambiarlo por el que obtuvimos en el paso 7

Y con esto ya estará funcional Google Maps para la próxima vez que se genere la APK

