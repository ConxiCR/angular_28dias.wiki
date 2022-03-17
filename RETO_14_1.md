### Formularios template driven form Angular   video1
https://www.youtube.com/watch?v=AYOQB6leTts&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=14

https://github.com/domini-code/reto-angular-formularios

Dos enfoques para trabajar con formularios: Template-drive forms y Reactives forms.

`Template-drive forms`(formulario de contactos sencillo, suscripción de email, cosas sencillas sin campos anidados)

* Creamos carpeta contact
* Creamos formulario en .html
* Maquetación de Angular con formularios ngForm. https://angular.io/api/forms/NgForm
* Creación del `Template variable reference` https://angular.io/api/forms/NgForm#template-variable-references para tener acceso a las variables de esa              Directiva. En `contact.component.ts`. En el app.module tenemos que importar los formularios

          <form (ngSubmit)="onSubmit(contactForm)" #contactForm="ngForm">
          
¿Cómo asociamos nuestros campos? Enlace unidireccional es simple no tiene que cargar data(sólo se incorporaran datos por el usuario y enviarlos al APi) otra manera      es cargar la data y enlazar con un model.

>Viene predefinido en Angular. Es un pipe de json

<pre>{{contactForm | json}}</pre>

![image](https://user-images.githubusercontent.com/67627523/157274675-05ee17dd-1585-40e4-8728-f592c16e0f47.png)


`opción 1` - El usuario introduce data, almacenamos la data y la enviamos al api. Una vía de comunicación. Mediante el atributo "name".
https://angular.io/api/forms/NgForm

Se pueden pasar values o el contactForm

<form (ngSubmit)="onSubmit(contactForm)" #contactForm="ngForm">

`opción 2` - si necesitamos cargar data en el formulario. Si necesitamos enviar data utilizamos el two-way data biding. `[(ngModel)]="model.name"` En lugar de utilizar directamente el ngModel utilizamos el banana on de box para hacer el two-way data binding. De esta manera enlazamos el html con el ts.


Para trabajar con formularios template driven hacen falta 3 cosas:

  1) Darle nombre a nuestro formulario mediante template template reference  #myForm="ngForm" 
  2) (ngSubmit)="onSubmitForm(myForm.value); 
  3) cada campo del formulario debe de tener el atributo nombre y la directiva NgModel

**Validaciones**
Se puede validar si se ha tocado un campo concreto, se haya introducido algún valor o sólo introduce el cursor y sale (onTouch). En el input #name="ngModel" en el <div [hidden]="name.valid || name.pristine" Sólo se muestra cuando el campo sea inválido o pristine cuando el usuario haya cambiado algo en la UI o se haya cambiado algo en la interface.

EL botón de enviar lo desabilitamos para que sólo sea válido si todo esta validado. En el button [disabled]="contactForm.invalid". No podrá hacer envíos.

También se puede validar el formulario des del .ts en el submit. Tendríamos que recibir todo el formulario en lugar del valor.
                
                onSubmit(values: any): void {
                        console.log('Form values', values);
                } sólo valor
                 onSubmit(values: any): void {
                        console.log('Form values', values);
                } con el form
                
![image](https://user-images.githubusercontent.com/67627523/157274933-46688c71-e5f1-48b6-bc94-d0af406add1a.png) La propiedad `value` nos da los valores introducidos en el formulario
![image](https://user-images.githubusercontent.com/67627523/157275411-bebd0aae-c20e-4fa5-8306-46b9f5f9c8f5.png) La propiedad `valid` se puede comprobar si es igual a true seguimos sino no hacemos nada
