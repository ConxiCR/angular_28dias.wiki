### Interpolación && one way data binding
https://www.youtube.com/watch?v=qjuYVJPb_Qg&list=PL_9MDdjVuFjFBed4Eor5qj1T0LLahl4z0&index=4

Nos permite escribir una cadena de texto entre elementos de html. 

        `<!--interpolación en elementos html-->
        <p>{{ title }} con Angular</p>
        <!--interpolación en cálculos matemáticos. One way, no se puede modificar-->
        <p>Total: {{ 5+5 }}</p>`
        
También se puede utilizar en los atributos.

        <!--interpolación en atributos-->
        <img src="{{ url }}" alt="">