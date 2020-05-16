# Instalaciones necesarias para iniciar el proyecto:

## Visual Studio:
Instalar Visual Studio y descargar los siguientes paquetes:
  * ES7 React/Redux/GraphQl/React-Native Snippets
  * Javascript(ES6)
  * Material Icon theme
  * React Native Snippet
  * Reactjs code snippets

## NodeJs:
Ir a la siguiente página [NodeJS](https://nodejs.org/es/download/) y descargar la versión LTS

## Yarn:
Yarn es una alternativa al npm utilizado para Angular.
Para instalar Yarn hay que ir a la siguiente página: [Yarn](https://classic.yarnpkg.com/en/docs/install)
En el caso de Windows basta con instalar el archivo .msi descargado de la página.
Para Mac es necesario tener primero instalado el instalador de paquetes "Homebrew". Una vez instalado hay que ejecutar el siguiente comando: `brew install yarn`
Comandos útiles de Yarn:
  * Para instalar un paquete: `yarn add nombre-paquete`
  * Para eliminar un paquete: `yarn remove nombre-paquete`

## React-Native con Expo:
Lo primero de todo es ir a [React Native](https://facebook.github.io/react-native/docs/getting-started).

La página web muestra cómo instalarlo con "npm", pero como se ha utilizado "yarn" el comando a utilizar sería: `yarn global add expo-cli`.

Para crear un proyecto de React Native hay que crear una carpeta y abrirla desde la terminal. Luego hay que utilizar el siguiente comando: `expo init nombreProyecto`. 

Luego hay que elegir la opción "blank" para que cree un proyecto vacío de JavaScript. 

En caso de que la terminal pregunte si queremos instalar las dependencias de Yarn hay que especificar que sí (y).
Una vez ha terminado el proceso de creación del proyecto habrá que moverse a la carpeta del proyecto y ejecutar el comando `yarn start`. Esto abrirá una pestaña en el navegador y en la terminal aparecerá un código QR. Para poder utilizar este código QR hay que descargarse la app Expo Client y así podremos ver de forma online la app de nuestro proyecto.