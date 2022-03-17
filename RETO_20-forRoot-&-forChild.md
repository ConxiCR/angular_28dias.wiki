RETO20 forRoot & forChild
https://www.youtube.com/watch?v=i8jRNClDGRg&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=21

imports: [RouterModule.`forRoot`(routes)], no sólo tiene que ver con las rutas, sino que estos métodos estáticos que nos proporciona Angular los podemos utilizar como una library(bibliotecas).

`forRoot` - se utiliza para colocar todas las rutas en el módulo principal raíz. Todo lo que no es lazy loading será eagle carga de manera inmediata todo el bondel. En principio, sólo se utiliza un `forRoot` en la aplicación. La intención es tener de manera directa. Lo que sea lazy loading tiene que ser `forChild` porque puede estar en otra factory (todo lo que va a necesitar la aplicación en ese momento). Al ser un módulo hijo Angular no lo carga en el inyector global. Se carga a demanda, cuando se necesita.

Son prácticamente iguales. La diferencia es que Angular utiliza un método u otro para saber si estamos en el inyector principal o en nuestro propio.