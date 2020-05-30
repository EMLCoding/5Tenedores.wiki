En React existe un elemento llamado "FlatList" permite mostrar un array de elementos y además paginarlos.

El componente se ha utilizado en ListRestaurants.js (components/Restaurants):
```javascript
<FlatList 
                    /* El array de datos */
                    data={restaurants}
                    /* Permite renderizar cada uno de los elementos del array de "data" */
                    renderItem={(restaurant) => <Restaurant restaurant={restaurant} navigation={navigation}/>}
                    /* Es obligatorio que sea asi */
                    keyExtractor={(item, index) => index.toString()}
                    /* Esta propiedad sirve para indicar cuando se va a ejecutar la funcion del onEndReached. Con 0.5 se va a ejecutar cuando estemos viendo la mitad del ultimo elemento de la lista */
                    onEndReachedThreshold={0.5}
                    /* Va a ejecutar la funcion handleLoadMore encargada de cargar nuevos restaurantes. Viene desde Restaurants.js */
                    onEndReached={handleLoadMore}
                    ListFooterComponent={<FooterList isLoading={isLoading} />}
                />

```

La propiedad onEndReached permite llamar a una función cuando se llega al final de la lista o cuando se llega a la parte de la lista indicada en "onEndReachedTreshold".

La función está creada en Restaurants.js (screens/Restaurants) y se pasa por "props" al ListRestaurants:

```javascript
// Función utilizada para ir cargando nuevos restaurantes. Con esto se consigue que la lista esté paginada
    const handleLoadMore = () => {
        const resultRestaurants = []

        /* El setIsLoading se utiliza para ver si quedan más restaurantes que cargar o no */
        restaurants.length < totalRestaurants && setIsLoading(true)

        db.collection("restaurants").orderBy("createAt", "desc").startAfter(startRestaurants.data().createAt).limit(limitRestaurants).get().then((response) => {
            if (response.docs.length > 0) {
                setStartRestaurants(response.docs[response.docs.length - 1])
            } else {
                setIsLoading(false)
            }

            response.forEach((doc) => {{
                const restaurant = doc.data()
                restaurant.id = doc.id
                resultRestaurants.push(restaurant)
            }})
            // Une los datos que ya había con los nuevos
            setRestaurants([...restaurants, ...resultRestaurants])
        })
     }
```
