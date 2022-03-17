###  Decorador @Input
https://www.youtube.com/watch?v=0JyLTgqGjYo&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=10

Un decorador se puede adjuntar a una clase método, propiedad. Modifica el comportamiento.

En un componente hijo la propiedad va a recibir un valor desde el padre

template: `<button>{{label}}</button>` => se puede hacer en el .html o utilizar el template del .ts

creamos un objeto changes que nos da el nuevo valor y el anterior.
dos properties color y label

        export class ButtonComponent implements OnInit, OnChanges, OnDestroy {
        @Input() color!: string;
        @Input() label!: string;
        @Input() selection!: string;

        constructor() { }
        ngOnChanges(changes:SimpleChanges): void{
        console.log('changes ->', changes);
        }
        ngOnInit(): void {
        console.log('OnInit');
        }
        ngOnDestroy(): void {
        console.log('OnDestroy');
        }
        }

![image](https://user-images.githubusercontent.com/67627523/156032460-ec1d9eba-32f7-4c07-a01a-f7cd4aee7a9d.png)
![image](https://user-images.githubusercontent.com/67627523/156032598-39c0b982-45a6-4cb0-8f58-ede216f2839b.png)