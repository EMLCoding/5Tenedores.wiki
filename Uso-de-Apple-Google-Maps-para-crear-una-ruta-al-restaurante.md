Cuando se muestran los datos de un restaurante aparece un mapa con la ubicación. Se va a permitir que al pulsar sobre el mapa se abra la app de Mapas del propio móvil, con la ubicación del restaurante ya fija, para que nos marque una ruta hasta él.

Lo primero que hay que hacer es instalar el componente necesario:
`yarn add react-native-open-maps@~0.3.5`

Este componente se ha utilizado en "Map.js" (components).
Primero hay que importarlo y después se ha creado una función que abrirá la app de mapas cuando se pulse sobre este:

```javascript
import React from 'react';
import MapView from 'react-native-maps';
// Componente que permitirá abrir la app de Mapas del móvil
import openMap from 'react-native-open-maps';

export default function Map(props) {

    const { location, name, height } = props

    // Permitirá abrir la app de mapas del móvil al pulsar sobre el mapa de los datos del restaurante
    const openAppMap = () => {
        openMap({
            /* latitude y longitude permiten que aparezca marcado la ubicación del restaurante */
            latitude: location.latitude,
            longitude: location.longitude,
            zoom: 19,
            query: name
        })
    }

    return (
        <MapView
            style={{height: height, width: "100%"}}
            initialRegion={location}
            onPress={openAppMap}
        >
            <MapView.Marker 
                coordinate={{
                    latitude: location.latitude,
                    longitude: location.longitude
                }}
            />
        </MapView>
    )
}
```
