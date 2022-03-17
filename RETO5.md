### Enlace de datos bidireccional && two way data binding
https://www.youtube.com/watch?v=EuFh5s5lYIU&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=5

Enlazar una propiedad que está en .ts imprimirla o tenerla en html y modificar su valor simultáneamente
`[(ngModel)]` (banana on the box) - importaremos el módulo del formulario. Crea una instancia del formControl para enlazar el modelo del form al input. Inyectamos en appmodule el FormsModule.

Pasos:
1. creamos la propiedad en .ts
2. creamos el input en .html
3. importamos el módulo FormsModule en .module
        
        <p>El nombre es: {{ name }}</p>
        <input type="text" [(ngModel)]="name">
        
![two-way data biding](https://user-images.githubusercontent.com/67627523/155089318-cb3713d6-cf2f-4059-8460-0569658d2702.png)