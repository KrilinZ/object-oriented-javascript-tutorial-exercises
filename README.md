<!-- hide -->
<div align="center">

# Object Oriented Programing In Javascript

[![Certified tutorial by 4Geeks Academy](https://img.shields.io/badge/4Geeks_Academy-Certified_tutorial-2563eb?style=for-the-badge)](https://4geeks.com/en/interactive-exercise/object-oriented-programing-in-javascript)
[![Autograded with LearnPack](https://img.shields.io/badge/LearnPack-8_autograded_exercises-2563eb?style=for-the-badge)](https://github.com/learnpack/learnpack)
[![Open in Codespaces](https://img.shields.io/badge/Open_in-Codespaces-fb5a1f?style=for-the-badge&logo=github)](https://codespaces.new/?repo=4GeeksAcademy/object-oriented-javascript-tutorial-exercises)

![Cover of the tutorial: the words Object Oriented Programming next to the yellow JavaScript hexagon logo, with the labels javascript and interactive underneath](https://raw.githubusercontent.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/master/.learn/assets/preview.png)

*These instructions are also available in [🇪🇸 Spanish](https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/blob/HEAD/README.es.md)*

</div>
<!-- endhide -->

This is an interactive LearnPack tutorial about object-oriented programming in JavaScript: 9 exercises, 8 of them automatically graded with Jest, and roughly 4 hours of work at a beginner level. You start by creating instances of the built-in `Date` class and finish writing your own classes with constructors, parameters, methods and calculated properties, editing real code inside `app.js`.

<!-- hide -->

## 📋 About this tutorial

- **Difficulty:** beginner.
- **Estimated duration:** 4 hours.
- **Technologies:** JavaScript (ES6 classes), Node.js, LearnPack, Jest.
- **Grading:** 8 of the 9 exercises run automatic tests; the first one is a reading introduction.
- **Languages:** every exercise ships instructions in English (`README.md`) and Spanish (`README.es.md`).

<!-- endhide -->

## 🎯 What will you learn?

Object-oriented programming is a way of organizing code around *objects* — small packages that keep data and the functions that operate on that data together. In this tutorial you practice the four pieces you need before anything else makes sense:

- **Instances.** How `new` turns a class into a usable object, starting with `Date`, a class JavaScript already gives you.
- **Class declaration.** How to write `class Person { }` and why class names use PascalCase.
- **Properties.** How to store data on an object with `this.something = value` inside the `constructor`.
- **Constructor parameters.** How to pass values in when you create the object, so not every `Person` is named Bob.
- **Methods.** How to add functions to a class and call them from an instance, like `myPrinter.printerTest()`.
- **Calculated properties.** Why an age should be computed from a birth date every time instead of being stored, and how to write the method that does it.

> 💡 This is a first contact with classes, not a full OOP course. The 9 exercises do not cover inheritance (`extends`), `static` members, getters and setters, or private fields (`#field`). You will be ready for those right after finishing.

## 👀 What will you build?

Nine exercises, in this order. Each one is a folder inside `exercises/` with its own instructions and its own test:

1. **Introduction** — a short reading exercise that lays out the road map. No code and no test here.
2. **Create an instance of a `DateTime`** — instantiate `new Date()` and print today's date with the exact shape `Today is: 8-23-2018` (month-day-year). Remember `getMonth()` is zero-based, so you add 1.
3. **Create a new class** — declare an empty `class Person`, using the PascalCase convention.
4. **Define your first properties** — give `Person` a constructor with three string properties in camelCase: `name` (`"Bob"`), `lastName` (`"Dylan"`) and `birthDate` (`"May 24, 1941"`).
5. **Constructor params** — rewrite that constructor so `name`, `lastName` and `birthDate` arrive as parameters, in that order, and two different people can be created from the same class.
6. **Hello world with classes** — a `Printer` class is already written; create an instance called `myPrinter`, store the result of `printerTest()` in `testResult` and print it.
7. **Print with the `Printer` class** — add a second method, `getModel()`, that returns the value of `_model` so the existing `console.log` prints `The model of the printer is: TX-200`.
8. **Create a simple class** — fill in a `Counter` class whose `constructor`, `increaseOne()`, `decreaseOne()` and `getValue()` are all empty, so the console prints `1`, `3` and `1`.
9. **Calculated property** — add `canDrinkAlcohol()` to a `Person` class that already knows how to compute an age, returning `true` when `getAge()` is 21 or more and `false` otherwise.

## 🎓 What do you need before starting?

You need the JavaScript basics and nothing else:

- Variables (`let`, `const`), strings and template literals, functions, `return` and `console.log`. If any of that sounds new, do the [JavaScript beginner tutorial](https://4geeks.com/en/interactive-exercise/javascript-beginner-exercises) first.
- A GitHub account if you want to run everything in the cloud with Codespaces — in that case there is nothing to install on your computer.
- Node.js if you prefer to work locally. The included dev container runs Node 22, and the tests run on Jest 29.

No HTML, CSS or DOM knowledge is required: every exercise runs in the console, there are no `index.html` or `style.css` files in this tutorial.

## ✅ How does the automatic grading work?

Eight of the nine exercise folders contain a `test.js` file that LearnPack runs with Jest every time you save. Two techniques are used, and knowing which one is checking you saves a lot of confusion:

- **Reading your variables.** The test loads `app.js` with `rewire` and pulls variables out by name — `Person`, `mrBob`, `mary`, `july`, `myPrinter` and `testResult`. If you rename them, the test cannot find them and fails even if your logic is perfect.
- **Capturing your output.** `console.log` is replaced by a mock that records everything you print. The tests then check both **how many times** you printed and whether the text **matches** the expected string.

Exercise 03 adds a third check: a regular expression is run over the source of your `app.js` to confirm the literal `class Person` declaration is there.

Three exercises (02, 04 and 08) also ship a `solution.hide.js` file with a reference implementation, hidden from the file explorer while you work.

## 💡 What mistakes should you avoid?

These are the failures that the tests in this specific tutorial catch most often:

- **Dropping the colon in exercise 02.** The starter line prints `Today is ` without one, and there is a dedicated test that only checks the output contains `:`. The expected format is `Today is: 8-23-2018`, with no leading zeros and with `getMonth() + 1`.
- **Adding or removing `console.log` calls.** The tests count them: exactly one call in exercises 02, 06, 07 and 09, and exactly three in exercise 08. An extra debug print is enough to turn the exercise red, so clean them up before saving.
- **Printing when you should return.** In exercises 07, 08 and 09 the `console.log` is already written below your work, so your method only has to hand back the value: `getModel()` must **return** the string in `_model`, `getValue()` must **return** `this.counter`, and `canDrinkAlcohol()` must **return** the boolean `true` or `false`. A method that calls `console.log` and returns nothing fails. Exercise 06 is the exception: there the printing is the part you have to write.
- **Renaming the underscored properties in exercise 05.** The comparison is made against an object with `_name`, `_lastName` and `_birthDate`. Change only the constructor signature and the values assigned; keep the underscore, and do not touch the code below the `//do not edit below this line` comment.
- **Wrong casing in exercise 04.** The test does a deep comparison against an object whose keys are exactly `name`, `lastName` and `birthDate`. `last_name`, `LastName` or an extra property makes the objects different and the test fails.
- **Touching more of the given class than you were asked to.** In exercises 06 to 09 the tests rebuild `Printer`, `Counter` and `Person` internally and compare against that copy. Exercise 08 does want you to fill the empty bodies of `Counter`, but everywhere else you only add the method the instructions name and leave `_brand`, `_model` and `getAge()` exactly as they are.

## ❓ Frequently asked questions

### Do I need to install anything to start?

No. The fastest path is opening the repository in GitHub Codespaces: the dev container installs LearnPack, the Node plugin and Jest for you, and the tutorial opens inside VS Code in your browser. Installing locally is only needed if you prefer working offline.

### What is LearnPack and why does this tutorial use it?

LearnPack is the tool that turns a folder of exercises into a guided, self-graded tutorial: it shows the instructions next to your code editor, runs the tests when you save, and moves you to the next exercise. It is published on npm as `@learnpack/learnpack`, it is what makes `learnpack start` work, and it is also what runs this tutorial on the web.

### Is it available in Spanish?

Yes. Every exercise has a `README.es.md` next to the English one, and LearnPack lets you switch language from inside the tutorial. The web version lives at [Programación Orientada a Objetos en Javascript](https://4geeks.com/es/interactive-exercise/object-oriented-programing-in-javascript-es).

### How much does it cost?

Nothing to open. The repository is public, LearnPack installs for free from npm, and GitHub Codespaces includes a free monthly quota that is more than enough for a 4-hour tutorial. Note that this repository does not include a LICENSE file, so the exercise content itself is not released under an open-source license; the code you write in your own copy is yours.

### My code works but the test still fails, what should I check?

In order: the exact names of your variables and methods, the number of `console.log` calls, and whether your method returns the value instead of printing it. Those three account for almost every false negative here. If the output looks right character by character and the test is still red, compare it with the expected text in the exercise instructions — the match is literal.

### What should I learn after this?

Practice classes on a larger scale with [Master JavaScript by practicing](https://4geeks.com/en/interactive-exercise/master-javascript-exercises). If you have not manipulated a web page from JavaScript yet, [learn how to manipulate the DOM](https://4geeks.com/en/interactive-exercise/the-dom-exercises) is the natural next step. And if you want the same concepts in another language, there is [Learn Object Oriented Programming with Python](https://4geeks.com/en/interactive-exercise/object-oriented-programing-with-python).

<!-- hide -->

## 📚 Related tutorials

This tutorial is one step in a longer series about web development. The recommended order is:

1. [Introduction to HTML](https://4geeks.com/en/interactive-exercise/html-exercises)
2. [Introduction to CSS](https://4geeks.com/en/interactive-exercise/css-exercises)
3. [Introduction to JavaScript](https://4geeks.com/en/interactive-exercise/javascript-beginner-exercises)
4. [JavaScript functions](https://4geeks.com/en/interactive-exercise/javascript-functions-exercises-tutorial)
5. [Introduction to the DOM](https://4geeks.com/en/interactive-exercise/the-dom-exercises)
6. [Using events and the DOM](https://4geeks.com/en/interactive-exercise/javascript-events-exercises)
7. [Object Oriented Programming](https://4geeks.com/en/interactive-exercise/object-oriented-programing-in-javascript) ← you are here now 🔥

## 🚀 How to start

Pick whichever fits you best:

- **GitHub Codespaces (recommended):** [open the tutorial in Codespaces](https://codespaces.new/?repo=4GeeksAcademy/object-oriented-javascript-tutorial-exercises). Wait for the container to finish building; if the exercises do not start on their own, type `learnpack start` in the terminal.
- **On the web:** run it at [4geeks.com](https://4geeks.com/en/interactive-exercise/object-oriented-programing-in-javascript), no setup at all.
- **On your machine:** follow the local installation below.

## 💻 Local installation

1. Install LearnPack and its Node plugin globally (you need Node.js installed; the dev container of this repository uses Node 22):

   ```sh
   npm i @learnpack/learnpack@5.0.348 -g
   learnpack plugins:install @learnpack/node@1.1.15
   ```

2. Install Jest globally, which is what runs the exercise tests:

   ```sh
   npm i jest@29.7.0 -g
   ```

3. Clone this repository and enter the folder:

   ```sh
   git clone https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises.git
   cd object-oriented-javascript-tutorial-exercises
   ```

4. Start the tutorial from the root of the project:

   ```sh
   learnpack start
   ```

## 📝 How the exercises are organized

Every exercise lives in its own folder inside `exercises/` and contains, at most, these files:

- **`README.md` and `README.es.md`:** the instructions, in English and Spanish.
- **`app.js`:** the only file you need to edit; it is the one Node executes.
- **`test.js`:** the Jest script that grades you. You do not need to open it, although reading it is a great way to understand why something fails.
- **`solution.hide.js`:** a reference solution, present in 3 of the 9 exercises.

Found a bug or a typo? [Open an issue](https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/issues) — pull requests are welcome too.

## 🤝 Contributors

Thanks to these wonderful people ([emoji key](https://github.com/kentcdodds/all-contributors#emoji-key)):

1. [Alejandro Sánchez (@alesanchezr)](https://github.com/alesanchezr): 💻 code, 🤔 idea, ⚠️ tests, 👀 reviews, ✅ tutorial, 📖 documentation.
2. [Paolo (@plucodev)](https://github.com/plucodev): 🐛 bug reports, 💻 code, 🌎 translation.

See the [full list of contributors](https://github.com/4GeeksAcademy/object-oriented-javascript-tutorial-exercises/graphs/contributors). This project follows the [all-contributors](https://github.com/kentcdodds/all-contributors) specification: contributions of any kind are welcome.

This and many other exercises are built for students of the [4Geeks Academy Coding Bootcamp](https://4geeksacademy.com/us/coding-bootcamp), by [Alejandro Sánchez](https://github.com/alesanchezr) and many other contributors.

<!-- endhide -->
