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

