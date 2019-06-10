## Librerias y versiones utilizadas
* Aplicación base con Angular en su versión 7.3.8
* Servicios rest para comunicarse con la aplicación backend
* ng-bootstrap en su versión 4.1.2 para visualización de elementos con estilo
* Typescript en su versión 3.2.2 para el código interno de la aplicación

## Arquitectura interna
Para explicar el funcionamiento al realizar cualquier accion vamos a tomar como ejemplo el alta de un alojamiento:

![Captura](https://i.imgur.com/aWwmgXO.png)

1. _Se llenan todos los campos en la pantalla para que no haya ningún error por validación_
2. _Se clickea el botón Crear Alojamiento._
3. _Se realiza la llamada al servicio correspondiente (En este caso, el de crear alojamiento, pero puede ser cualquiera)._
4. _Se realiza lo necesario segun el servicio invocado en backend, mientras en frontend se espera la respuesta._
5. _Al llegar la respuesta, si es correcta se redirige a la página de consulta de alojamientos, y si es error, se informa el mismo en pantalla además de guardarse en el log de la aplicación._
 


## Separación de layers
La separación de layers en la aplicación sigue la regla de que cada componente se haga cargo de lo que le corresponde (por ejemplo, el componente de alta de alojamientos NO puede tener lógica de otros componentes, como el del listado de alojamientos). 

De la misma forma, ningún componente realiza una llamada directa a un servicio rest, sino que utiliza los controllers creados que se encargan de comunicarse con los distintos servicios externos para obtener la información.