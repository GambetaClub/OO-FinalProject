<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="OO-FinalProject icon"></p>

<div align="center">

# Paint

**A small Java Swing drawing program.**

</div>

Coursework: final project of an object-oriented programming class, built as a group project.

## What it does

- Draw rectangles, circles, triangles, lines and freehand pen strokes by dragging.
- Pick one of seven colors, filled or outlined shapes, and line width.
- Undo the last shape.

Each shape extends an abstract `Shape` class and draws itself. `UML Diagram.ucls` shows the design.

## How to run

Import the folder into Eclipse and run `Main`, or from a terminal:

```sh
javac -d out src/jalif/mariano/shapes/*.java src/jalif/jalif/indwes/myemail/edu/{Canvas,Main,PaintProgram}.java
java -cp out jalif.jalif.indwes.myemail.edu.Main
```

`PaintTest.java` needs JUnit.

## Credits

Written by the project group. The code uses only the Java standard library and JUnit.
