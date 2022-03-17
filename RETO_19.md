### Lazy loading rutas Angular
https://www.youtube.com/watch?v=dGqMnCUmr30&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=20

EL lazy loading nos puede ayudar a mejorar el performance de la aplicación. 

Lazy loading o carga diferida es la técnica que utiliza Angular. Retrasa la carga de un determinado módulo hasta que el usuario o la aplicación lo necesita.

`ng build` - Angular preparará la aplicación para llevar a producción. Carga todos los módulos se necesiten o no.
Vamos a decirle a Angular el módulo específico lo queremos cuando realmente se necesite:

- Creamos un módulo que nos creará dos módulos `ng g m contact-reactive --routing true`:
- genera un feature module  https://angular.io/guide/feature-modules (Este módulo estará de manera independiente)
- genera un módulo de rutas

`app-routing.module.ts` 

- Copiamos la ruta desde el módulo principal al nuevo módulo-routing.
- Redirigimos hacía la nueva ruta. Creamos un path con la misma ruta. Utilizamos la propiedad `loadChildren` y utilizando la sintaxis de dynamic import                  (importando el módulo de manera dinámica). Le pasamos un string con la ruta del nuevo módulo. Nos va a devolver una promesa que nos va a devolver el módulo
        
        {path: 'contact-reactive', loadChildren: ()=>
                import ('./contact-reactive/contact-reactive.module').then(m => m.ContactReactiveModule)
        },
        
 `contact-reactive-routing.module.ts`(tiene la misma configuración que el app-routing.module.ts)
 
 En el feature module `contact-reactive.module.ts` tenemos que declarar en declarations el formulario `ContactReactiveComponent` 
 y borrarlo del módulo general `app.module.ts`. 
        
 Nos da un error que nos indica que hay que importar el módulo de formularios reactivos (ReactiveFormsModule). También lo podemos borrar del módulo principal.
                
        Error: src/app/contact-reactive/contact-reactive.component.html:3:31 - 
        error NG8002: Can't bind to 'formGroup' since it isn't a known property of 'form'.      

                     
        <form (ngSubmit)="onSubmit()" [formGroup]="contactForm">
                                      ~~~~~~~~~~~~~~~~~~~~~~~~~
                                                        
![image](https://user-images.githubusercontent.com/67627523/158571246-e7bc2e38-e663-4ef6-be52-0498c14a840a.png)