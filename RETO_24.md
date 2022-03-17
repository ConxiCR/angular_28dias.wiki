### Content Projection en Angular (proyección de contenido en Angular)
https://www.youtube.com/watch?v=UMYuF7-CTfg&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=25
          
[content projection Angular documentation](https://angular.io/guide/content-projection)

La proyección de contenido es un patrón en el que inserta o proyecta el contenido que desea usar dentro de otro componente. Es útil para la reutilización de componentes.
  
Por ejemplo, podría tener un componente Tarjeta que acepte contenido proporcionado por otro componente.

Implementaciones posibles:

        . Single-slot content projection
        . Multi-slot content projection
        . Conditional content projection

=> Creamos un nuevo componente `ng g c card -m app`
          
=> Creamos una card de bootstrap
          
=> Llamamos al nuevo componente `en home.component.html`. Creamos todas las `cards` que queramos.
          
**Como implementamos el contect projection?**
          
***En el card.component.html***  
          
              - Definimos <ng-content></ng-content>
                          <ng-content select="[card-body]"></ng-content> 
              - Nos da la opción de un selector para definir en qué slot queremos trabajar el contenido. Le podemos pasar clases, id o atributos. 
                Las clases son menos controlables. En este caso, colocamos un atributo.
          
***En el home.component.html***
          
                - Pasamos nuestro contenido. 
                - Se renderiza de una manera más fácil que con el input, pero no de manera dinámica. 
                - Da igual el orden ya que se rige por los slots.
                - Se puede reutilizar de manera fácil.
                - Se cambia el content.