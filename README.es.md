<!-- hide -->
<div align="center">

# Programación Orientada a Objetos en Javascript

[![Tutorial certificado por 4Geeks Academy](https://img.shields.io/badge/4Geeks_Academy-Tutorial_certificado-2563eb?style=for-the-badge)](https://4geeks.com/es/interactive-exercise/object-oriented-programing-in-javascript-es)
[![Corregido con LearnPack](https://img.shields.io/badge/LearnPack-8_ejercicios_autocorregidos-2563eb?style=for-the-badge)](https://github.com/learnpack/learnpack)
[![Abrir en Codespaces](https://img.shields.io/badge/Abrir_en-Codespaces-fb5a1f?style=for-the-badge&logo=github)](https://codespaces.new/?repo=4GeeksAcademy/object-oriented-javascript-tutorial-exercises)

![Portada del tutorial: las palabras Object Oriented Programming junto al hexágono amarillo del logo de JavaScript, con las etiquetas javascript e interactive debajo](https://raw.githubusercontent.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/master/.learn/assets/preview.png)

*Estas instrucciones también están disponibles en [🇺🇸 inglés](https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/blob/HEAD/README.md)*

</div>
<!-- endhide -->

Este es un tutorial interactivo de LearnPack sobre programación orientada a objetos en JavaScript: 9 ejercicios, 8 de ellos con corrección automática mediante Jest, y unas 4 horas de trabajo con nivel principiante. Empiezas creando instancias de la clase `Date` que ya trae el lenguaje y terminas escribiendo tus propias clases con constructor, parámetros, métodos y propiedades calculadas, editando código real dentro de `app.js`.

<!-- hide -->

## 📋 Sobre este tutorial

- **Dificultad:** principiante.
- **Duración estimada:** 4 horas.
- **Tecnologías:** JavaScript (clases de ES6), Node.js, LearnPack, Jest.
- **Corrección:** 8 de los 9 ejercicios ejecutan tests automáticos; el primero es una introducción de lectura.
- **Idiomas:** cada ejercicio incluye instrucciones en español (`README.es.md`) y en inglés (`README.md`).

<!-- endhide -->

## 🎯 ¿Qué vas a aprender?

La programación orientada a objetos consiste en organizar el código alrededor de *objetos*: paquetes pequeños que guardan juntos unos datos y las funciones que trabajan con esos datos. En este tutorial practicas las cuatro piezas que hay que entender antes de que todo lo demás tenga sentido:

- **Instancias.** Cómo `new` convierte una clase en un objeto que puedes usar, empezando por `Date`, una clase que JavaScript ya te da hecha.
- **Declarar una clase.** Cómo escribir `class Person { }` y por qué los nombres de clase se escriben en PascalCase.
- **Propiedades.** Cómo guardar datos dentro de un objeto con `this.algo = valor` dentro del `constructor`.
- **Parámetros del constructor.** Cómo pasar valores al crear el objeto para que no todas las personas se llamen Bob.
- **Métodos.** Cómo añadir funciones a una clase y llamarlas desde una instancia, como `myPrinter.printerTest()`.
- **Propiedades calculadas.** Por qué la edad conviene calcularla a partir de la fecha de nacimiento en lugar de guardarla, y cómo escribir el método que lo hace.

> 💡 Esto es un primer contacto con las clases, no un curso completo de POO. Los 9 ejercicios no tocan herencia (`extends`), miembros `static`, getters y setters ni campos privados (`#campo`). Al terminar estarás listo para dar ese paso.

## 👀 ¿Qué vas a construir?

Nueve ejercicios, en este orden. Cada uno es una carpeta dentro de `exercises/` con sus instrucciones y su propio test:

1. **Introducción** — un ejercicio corto de lectura que te enseña el recorrido. Aquí no hay código ni test.
2. **Crear una instancia de `DateTime`** — instanciar `new Date()` e imprimir la fecha de hoy con el formato exacto `Today is: 8-23-2018` (mes-día-año). Ojo: `getMonth()` empieza en 0, así que hay que sumarle 1.
3. **Crear una clase nueva** — declarar una clase `Person` vacía, siguiendo la convención PascalCase.
4. **Definir tus primeras propiedades** — darle a `Person` un constructor con tres propiedades de tipo string en camelCase: `name` (`"Bob"`), `lastName` (`"Dylan"`) y `birthDate` (`"May 24, 1941"`).
5. **Parámetros del constructor** — reescribir ese constructor para que `name`, `lastName` y `birthDate` lleguen como parámetros, en ese orden, y poder crear dos personas distintas con la misma clase.
6. **Hola mundo con clases** — la clase `Printer` ya viene escrita; crea una instancia llamada `myPrinter`, guarda el resultado de `printerTest()` en `testResult` e imprímelo.
7. **Imprimir con la clase `Printer`** — añadir un segundo método, `getModel()`, que devuelva el valor de `_model` para que el `console.log` que ya existe imprima `The model of the printer is: TX-200`.
8. **Crear una clase sencilla** — completar una clase `Counter` cuyo `constructor`, `increaseOne()`, `decreaseOne()` y `getValue()` están todos vacíos, para que la consola muestre `1`, `3` y `1`.
9. **Propiedad calculada** — añadir `canDrinkAlcohol()` a una clase `Person` que ya sabe calcular la edad, devolviendo `true` cuando `getAge()` sea 21 o más y `false` en caso contrario.

## 🎓 ¿Qué necesitas antes de empezar?

Solo las bases de JavaScript, nada más:

- Variables (`let`, `const`), strings y template literals, funciones, `return` y `console.log`. Si algo de esto te suena raro, haz antes el [tutorial de JavaScript para principiantes](https://4geeks.com/es/interactive-exercise/ejercicios-javascript-para-principiantes).
- Una cuenta de GitHub si quieres trabajar en la nube con Codespaces: en ese caso no instalas nada en tu ordenador.
- Node.js si prefieres trabajar en local. El contenedor de desarrollo incluido usa Node 22 y los tests corren sobre Jest 29.

No hace falta saber HTML, CSS ni DOM: todos los ejercicios se resuelven en la consola y en este tutorial no hay ficheros `index.html` ni `style.css`.

## ✅ ¿Cómo funciona la corrección automática?

Ocho de las nueve carpetas de ejercicio contienen un fichero `test.js` que LearnPack ejecuta con Jest cada vez que guardas. Se usan dos técnicas, y saber cuál te está evaluando te ahorra mucha frustración:

- **Leer tus variables.** El test carga `app.js` con `rewire` y saca las variables por su nombre: `Person`, `mrBob`, `mary`, `july`, `myPrinter` y `testResult`. Si las renombras, el test no las encuentra y falla aunque tu lógica sea impecable.
- **Capturar lo que imprimes.** `console.log` se sustituye por un mock que graba todo lo que sale por consola. Después los tests comprueban **cuántas veces** has impreso y si el texto **coincide** con el esperado.

El ejercicio 03 añade una comprobación extra: se ejecuta una expresión regular sobre el código de tu `app.js` para confirmar que la declaración literal `class Person` está ahí.

Tres ejercicios (02, 04 y 08) incluyen además un fichero `solution.hide.js` con una solución de referencia, oculta en el explorador mientras trabajas.

## 💡 ¿Qué errores debes evitar?

Estos son los fallos que más veces detectan los tests de este tutorial en concreto:

- **Comerte los dos puntos en el ejercicio 02.** La línea de partida imprime `Today is ` sin ellos y hay un test dedicado que solo comprueba que la salida contenga `:`. El formato esperado es `Today is: 8-23-2018`, sin ceros a la izquierda y con `getMonth() + 1`.
- **Añadir o quitar llamadas a `console.log`.** Los tests las cuentan: exactamente una en los ejercicios 02, 06, 07 y 09, y exactamente tres en el 08. Un `console.log` de depuración que se te olvide basta para suspender el ejercicio.
- **Imprimir cuando lo que toca es devolver.** En los ejercicios 07, 08 y 09 el `console.log` ya está escrito debajo de tu código, así que tu método solo tiene que entregar el valor: `getModel()` tiene que **devolver** el string de `_model`, `getValue()` tiene que **devolver** `this.counter` y `canDrinkAlcohol()` tiene que **devolver** el booleano `true` o `false`. Un método que hace `console.log` y no devuelve nada falla. El ejercicio 06 es la excepción: ahí la impresión es justo lo que tienes que escribir tú.
- **Renombrar las propiedades con guion bajo del ejercicio 05.** La comparación se hace contra un objeto con `_name`, `_lastName` y `_birthDate`. Cambia solo la firma del constructor y los valores que asignas; conserva el guion bajo y no toques el código que está debajo del comentario `//do not edit below this line`.
- **Equivocarte con las mayúsculas en el ejercicio 04.** El test compara en profundidad contra un objeto cuyas claves son exactamente `name`, `lastName` y `birthDate`. Con `last_name`, `LastName` o una propiedad de más, los objetos ya no son iguales y el test falla.
- **Tocar de la clase que te dan más de lo que te piden.** En los ejercicios 06 a 09 los tests reconstruyen `Printer`, `Counter` y `Person` por dentro y comparan contra esa copia. El ejercicio 08 sí quiere que rellenes los cuerpos vacíos de `Counter`, pero en el resto solo añades el método que nombran las instrucciones y dejas `_brand`, `_model` y `getAge()` exactamente como están.

## ❓ Preguntas frecuentes

### ¿Tengo que instalar algo para empezar?

No. El camino más rápido es abrir el repositorio en GitHub Codespaces: el contenedor instala LearnPack, el plugin de Node y Jest por ti, y el tutorial se abre dentro de VS Code en el navegador. Instalar en local solo hace falta si prefieres trabajar sin conexión.

### ¿Qué es LearnPack y por qué lo usa este tutorial?

LearnPack es la herramienta que convierte una carpeta de ejercicios en un tutorial guiado y autocorregido: muestra las instrucciones junto a tu editor, ejecuta los tests cuando guardas y te pasa al siguiente ejercicio. Se publica en npm como `@learnpack/learnpack`, es lo que hace funcionar el comando `learnpack start` y también lo que ejecuta este tutorial en la web.

### ¿Está disponible en inglés?

Sí. Cada ejercicio tiene su `README.md` en inglés junto al de español, y LearnPack permite cambiar de idioma desde dentro del tutorial. La versión web en inglés es [Object Oriented Programing In Javascript](https://4geeks.com/en/interactive-exercise/object-oriented-programing-in-javascript).

### ¿Cuánto cuesta?

Abrirlo no cuesta nada. El repositorio es público, LearnPack se instala gratis desde npm y GitHub Codespaces incluye una cuota mensual gratuita de sobra para un tutorial de 4 horas. Eso sí: este repositorio no incluye fichero LICENSE, así que el contenido de los ejercicios no está publicado bajo una licencia de código abierto; el código que escribas en tu propia copia es tuyo.

### Mi código funciona pero el test sigue en rojo, ¿qué reviso?

Por este orden: los nombres exactos de tus variables y métodos, el número de llamadas a `console.log` y si tu método devuelve el valor en lugar de imprimirlo. Esos tres motivos explican casi todos los falsos negativos aquí. Si la salida te parece idéntica carácter a carácter y aun así falla, compárala con el texto esperado en las instrucciones del ejercicio: la coincidencia es literal.

### ¿Qué aprendo después de esto?

Practica clases a mayor escala con [Domina JavaScript practicando](https://4geeks.com/es/interactive-exercise/master-javascript-exercises-es). Si todavía no has manipulado una página web desde JavaScript, [aprender a manipular el DOM](https://4geeks.com/es/interactive-exercise/the-dom-exercises-es) es el siguiente paso natural. Y si quieres los mismos conceptos en otro lenguaje, tienes [Aprende Programación Orientada a Objetos con Python](https://4geeks.com/es/interactive-exercise/aprende-programacion-orientada-a-objetos-con-python).

<!-- hide -->

## 📚 Tutoriales relacionados

Este tutorial es un paso dentro de una serie más amplia sobre desarrollo web. El orden recomendado es:

1. [Introducción a HTML](https://4geeks.com/es/interactive-exercise/html-exercises-es)
2. [Introducción a CSS](https://4geeks.com/es/interactive-exercise/css-exercises-es)
3. [Introducción a JavaScript](https://4geeks.com/es/interactive-exercise/ejercicios-javascript-para-principiantes)
4. [Funciones de JavaScript](https://4geeks.com/es/interactive-exercise/javascript-functions-exercises-tutorial-es)
5. [Introducción al DOM](https://4geeks.com/es/interactive-exercise/the-dom-exercises-es)
6. [Eventos y el DOM](https://4geeks.com/es/interactive-exercise/javascript-events-exercises-es)
7. [Programación Orientada a Objetos](https://4geeks.com/es/interactive-exercise/object-oriented-programing-in-javascript-es) ← estás aquí 🔥

## 🚀 Cómo empezar

Elige la opción que mejor te venga:

- **GitHub Codespaces (recomendado):** [abre el tutorial en Codespaces](https://codespaces.new/?repo=4GeeksAcademy/object-oriented-javascript-tutorial-exercises). Espera a que termine de construirse el contenedor; si los ejercicios no arrancan solos, escribe `learnpack start` en la terminal.
- **En la web:** ejecútalo en [4geeks.com](https://4geeks.com/es/interactive-exercise/object-oriented-programing-in-javascript-es), sin instalar nada.
- **En tu ordenador:** sigue la instalación local de aquí abajo.

## 💻 Instalación local

1. Instala LearnPack y su plugin de Node de forma global (necesitas Node.js instalado; el contenedor de desarrollo de este repositorio usa Node 22):

   ```sh
   npm i @learnpack/learnpack@5.0.348 -g
   learnpack plugins:install @learnpack/node@1.1.15
   ```

2. Instala Jest de forma global, que es lo que ejecuta los tests de los ejercicios:

   ```sh
   npm i jest@29.7.0 -g
   ```

3. Clona este repositorio y entra en la carpeta:

   ```sh
   git clone https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises.git
   cd object-oriented-javascript-tutorial-exercises
   ```

4. Arranca el tutorial desde la raíz del proyecto:

   ```sh
   learnpack start
   ```

## 📝 Cómo están organizados los ejercicios

Cada ejercicio vive en su propia carpeta dentro de `exercises/` y contiene, como mucho, estos ficheros:

- **`README.md` y `README.es.md`:** las instrucciones, en inglés y en español.
- **`app.js`:** el único fichero que necesitas editar; es el que ejecuta Node.
- **`test.js`:** el script de Jest que te corrige. No hace falta que lo abras, aunque leerlo es una forma buenísima de entender por qué algo falla.
- **`solution.hide.js`:** una solución de referencia, presente en 3 de los 9 ejercicios.

¿Has encontrado un fallo o una errata? [Abre un issue](https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/issues); los pull requests también son bienvenidos.

## 🤝 Colaboradores

Gracias a estas personas maravillosas ([leyenda de emojis](https://github.com/kentcdodds/all-contributors#emoji-key)):

1. [Alejandro Sánchez (@alesanchezr)](https://github.com/alesanchezr): 💻 código, 🤔 idea, ⚠️ tests, 👀 revisiones, ✅ tutorial, 📖 documentación.
2. [Paolo (@plucodev)](https://github.com/plucodev): 🐛 reporte de bugs, 💻 código, 🌎 traducción.

Consulta la [lista completa de colaboradores](https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/graphs/contributors). Este proyecto sigue la especificación [all-contributors](https://github.com/kentcdodds/all-contributors): toda contribución es bienvenida.

Este y muchos otros ejercicios están hechos para los alumnos del [Coding Bootcamp de 4Geeks Academy](https://4geeksacademy.com/es/inicio), por [Alejandro Sánchez](https://github.com/alesanchezr) y muchos otros colaboradores.

<!-- endhide -->
