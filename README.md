# Fe en Juego

Concurso bíblico católico con estilo de programa de televisión, pensado para parroquias, catequesis, grupos juveniles, retiros y noches en familia. Se juega en el navegador y se puede proyectar en pantalla grande.

## Cómo jugar

Abre `index.html` en cualquier navegador moderno. No necesita instalación ni conexión, salvo para cargar las tipografías de Google Fonts.

1. Pulsa **Abrir el telón**.
2. Elige el modo (por equipos o individual), los nombres, las categorías, cuántas preguntas por equipo (de 5 a 24), el tiempo y la dificultad.
3. Pulsa **¡Comenzar el juego!**

Teclado: `A`–`D` o `1`–`4` para responder, `Enter` para continuar.

## Qué incluye

- **137 preguntas** en 7 categorías: Antiguo Testamento, Nuevo Testamento, libros deuterocanónicos, Catecismo y sacramentos, María y los santos, año litúrgico y Misa, y **Consagración a Jesús por María (Totus Tuus)**, basada en el *Tratado de la verdadera devoción* de san Luis María Grignion de Montfort.
- Cada respuesta muestra su cita: Biblia según el canon católico de 73 libros (abreviaturas de la Biblia de la Conferencia Episcopal Española), Catecismo de la Iglesia Católica (CIC) o el Tratado (TVD).
- Turnos por equipos, robo de preguntas por la mitad de puntos, bonos por rapidez y por racha.
- Comodines por equipo: 50:50, +15 segundos y cambiar pregunta.
- Ronda de oro: la última pregunta de cada equipo vale el doble.
- Telón de apertura, rosetón de vitral, ruleta de categorías, suspenso antes de revelar, música y efectos sintetizados, fuegos artificiales y podio final.

## Editar las preguntas

Las preguntas están en `index.html`, en la constante `Q`. Cada una tiene este formato:

```js
["categoría", dificultad 1-3, "Pregunta", ["Respuesta correcta", "Incorrecta 1", "Incorrecta 2", "Incorrecta 3"], "Cita", "Explicación"]
```

La primera respuesta siempre es la correcta; el juego las mezcla al mostrarlas.

Se recomienda que un catequista o sacerdote revise el contenido antes de usarlo con un grupo.
