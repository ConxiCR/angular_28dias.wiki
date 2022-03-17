### Formularios template driven form Angular   video2
https://www.youtube.com/watch?v=epSVNMtG80I&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=15

https://github.com/domini-code/reto-angular-formulariosSs&t=0s

[Formularios Reactivos](https://www.youtube.com/watch?v=jJuE7-9T6Ss&t=0s)

Todo parte de una clase `ABSTRACTCONTROL` que tiene varias subcontrol `FormControl`con un input, `FormGroup`y el `FormArray`.

`Reactives Forms Directives`(FormGroup, FormControl, FormControlNative, FormGroupName y FormArray)

* Creamos un nuevo componente `contact-reactive`
* Ponemos el componente en el app.component.html <app-contact-reactive></app-contact-reactive>
* Importamos el módulo de formularios reactivos al app.module.ts `ReactiveFormsModule`
* Copiamos el formulario de contact a contact-reactive. Se pueden combinar los dos tipos de formularios.
* No necesitamos en ngModel ni la referencia para la validación.
* Utilizamos la directiva formControlName="name"
* ¿Cómo gestionamos el formulario con el reactivo? En lugar de la variable de referencia utilizamos el [formGroup] + nombre del formulario.
* Creamos método y propiedad.

`OPCIÓN ADICIONAL:` Cuando tenemos un sólo input podríamos trabajar con esta opción: trabajar con el FormControl. Podremos ver cada vez que cambie el valor del input con un observable.

![image](https://user-images.githubusercontent.com/67627523/157436144-b75a42aa-7e36-476a-a783-c362b590ce19.png)

* Creamos un método para iniciar el formulario. Que va a devolver un FormGroup. 
* Declararemos las propiedades del formulario con el FormBuilder (creador de formularios). Para poder utilizarlo tenemos que hacer la importación al constructor. Podremos escoger entre(array, control y un `group`). El `group` es un método que espera un objeto a donde definir los campos.
* Los campos están formados por el nombre del campo y argumentos. El 1r argumento puede ser null, vacío o definido. EL segundo las diferentes validaciones simples o en [] para pasar más de una. Pueden ser más de una. Como lo vamos a devolver `return`.

        initForm(): FormGroup{
                return this.fb.group({
                        name: ['', [Validators.required, Validators.minLength(3)]], (mínimo de caracteres 3)
                        checkAdult: ['', [Validators.required]],
                        department: [''],
                        comment: ['', [Validators.required]],
                })
        }
* Igualamos la propiedad `contactForm` en el `ngOnInit` con resultado del método `initForm`. La propiedad tiene el modelo de datos.
* Aplicamos el contactForm en el html.
 Validaciones: 

 campo name - directiva `ngIf`. 
 
  Accedemos al formulario mediante el `contactForm.get` y como string el nombre del campo comprobamos si ha sido tocado, pero también tiene que ser invalido. Propiedad `errors` que sólo existe si hay errores porque puede ser null. Tiene que ser requerido.

        <div *ngIf="contactForm.get('name')?.touched && contactForm.get('name')?.errors?.['required']" class="alert alert-danger">
        
- Otra validación es que sea tocada y que tenga más de 3 caracteres: `minlength tiene que ir en minúsculas`
        <div *ngIf="contactForm.get('name')?.touched && contactForm.get('name')?.errors?.['minlength']" class="alert alert-danger">Name must be longer then 3 characters.</div>
        
-> Se puede hacer de forma dinámica por si el método cambiara `Name must be longer than{{contactForm.get('name')?.errors?.['minlength']?.requiredLength}}characters.`

Para indicarle data podemos utilizar el patchValue. p.e: 
                        onPathValue(): void {
                                this.contactForm.patchValue({ name: 'Hola'}); y declararlo en el ngOnInit
                        }
                        
![image](https://user-images.githubusercontent.com/67627523/157476145-9378c62d-0c53-462d-8f0b-52bb4d02273c.png)
