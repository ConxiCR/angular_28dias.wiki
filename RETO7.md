### ¿Qué son las directivas de atributos? ngClass, ngStyle
https://www.youtube.com/watch?v=9ZExEHDREeQ&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=7

`ngClass` permite de manera dinámica añadir o eliminar una clase de un elemento

        <ul *ngFor="let city of cities">
           <!--<li {{city}}</li>-->
            <!--pasamos un string. Clase-->
            <li [ngClass]= "'selected blue'">{{city}}</li>
            <!--pasamos un array de strings. Siempre es más fácil añadir clases-->
            <li [ngClass]= "['selected', 'blue']">{{city}}</li>
            <!--pasamos un objeto. Si la condición se cumple se aplica la clase-->
            <li [ngClass]= "{'selected': city === 'Barcelona', 'blue': city != 'Barcelona'}">{{city}}</li>
        </ul>

`ngStyle` para cuando se necesite aplicar estilo directamente en el html sin scss

        <ul *ngFor="let city of cities">
           <li [ngStyle]= "{'color': 'white', 'background-color': city === 'Madrid' ? 'blue' : 'green'}">{{city}}</li>
        </ul>