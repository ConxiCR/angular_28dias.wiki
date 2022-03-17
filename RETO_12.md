### Mecanismo de detección de cambio Angular (Change Detection)
https://www.youtube.com/watch?v=UTT90NU_a0A

https://angular.io/api/core/ChangeDetectorRef#usage-notes

https://angular.io/errors/NG0100

https://angular.io/api/core/ChangeDetectionStrategy

`Change detection:` mecanismo que tiene Angular para detectar cuando el modelo cambia renderizar la vista sobre esos cambios. Es el mecanismo que se encarga de tener actualizados los componentes de la web en todo momento.  Los cambios los producen los eventos del mouse, las llamadas http request, setInterval, setTimeOut. Hay dos estrategias:

        `Default` se encarga de actualizar cuando el modelo cambia para actualizar la vista y viceversa ya que es two ways.` CheckAlways`
        `OnPush` (bajo demanda) `CheckOnce`.
        
- Creamos un componente nuevo "cities"
- Para saber que está ocurriendo cuando se trabaja con componentes hijos todo funciona en forma de árbol. El ChangeDetection:
- En la pestaña de source en el inspector de código. Con ctrl + p buscamos el fichero vendor.js. Buscamos el método `tick()`. 
Es el encargado de determinar cuándo Angular vuelve a repintar la vista. Encima del número de línea, botón derecho escogemos logpoint y escribimos 'Inside tick()' y veremos cómo actúa Angular. Console y veremos dos `Inside tick` por los dos checks que hace Angular para verificar. Que sólo hace en modo desarrollo no en producción.

![image](https://user-images.githubusercontent.com/67627523/157274190-f7648d36-14c3-4c47-9a52-42f7f26ab874.png)

`form-new-item.component.ts` para renderizar. Y lo colocamos en cualquier parte del html. Lo replicamos en todos los componentes hijos.

1. Hay que imprimirlo: <p>Count: {{counterRender()}}</p>
2. Método: counterRender(): boolean{
    console.log('Render Form');
    return true;
  }

cambiamos la estrategia. Nos encargamos de que determinados componentes cambien cuando las propiedades cambien, ya que no dependen de nada externo. Para eso utilizamos el onPush.

changeDetection: ChangeDetectionStrategy.OnPush en todos los componentes con @Input @Output, ya que sólo dependen de la data que les introducimos por el input.