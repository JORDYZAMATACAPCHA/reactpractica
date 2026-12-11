### Q0
- Autor: Jordy Zamata
- Node: v24.21.0
- Navegador: Microsoft Edge
- Repositorio: https://github.com/JORDYZAMATACAPCHA/reactpractica


Explica qué estado del padre cambia al pulsar Cambiar padre +1.

Al pulsar "Cambiar padre +1" cambia el estado `seconds` de App (el padre).
Por eso App se ejecuta otra vez y vuelve a hacer el cálculo del catálogo.
Por eso también cambian los milisegundos de "Último cálculo".

### Q1
¿Por qué se ejecuta calculate si solo cambia el reloj?

Porque calculate está escrita dentro de App.
Cuando cambia el reloj, App se vuelve a ejecutar desde el principio,
y al pasar otra vez por la línea de calculate, la ejecuta de nuevo.
Lo hace aunque los productos y la categoría sigan igual.

### Q2
¿Se ha modificado necesariamente el DOM de Summary? Distingue cálculo, render y commit. Incluye una captura de consola de la situación inicial.

No. Cuando cambia el reloj, Summary se ejecuta otra vez (render), pero sigue mostrando lo mismo: "Todos".
Como no hay nada distinto que mostrar, React no cambia el DOM.

- Cálculo: se ejecuta calculate.
- Render: React ejecuta la función del componente.
- Commit: React cambia de verdad lo que se ve en pantalla. Aquí no pasa.