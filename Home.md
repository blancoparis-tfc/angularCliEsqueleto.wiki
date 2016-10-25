Este proyecto iremos haciendo las diferentes actualizaciones

# Angular cli 17 a la 18

En este caso simplemente hemos actualizado el package.json, con las nuevas versiones. (Por que si seguimos el procedimiento de angular cli, nos machaca nuestras configuraciones y da mas curro. Y solo han cambiado cosas en el package json.

> Pero para que funcione hemos tenido que realizar las siguientes actualizaciones en node :(, al menos para windows 7.

```
npm cache clean
npm install -g node-gyp
npm install --global --production windows-build-tools 
npm install -g node-pre-gyp
npm install -g chokidar
``` 

> esta información la he sacado de la siguiente incidencia de angular cli (https://github.com/angular/angular-cli/issues/1560)

> Hay que recordar que es una aplicación que esta en beta ha a veces tenemos que realizar apaños.

Borramos (node_modules)

```
npm update
```