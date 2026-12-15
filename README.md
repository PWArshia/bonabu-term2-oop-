# Java OOP Coursework | University of Bonab

Four Java projects from my second-semester Object-Oriented Programming course. Each project lives in its own folder and runs independently.

| Project | What it contains |
| --- | --- |
| [BigCalc](BigCalc) | A JavaFX calculator with a Maven build. |
| [gBigNamCalc](gBigNamCalc) | Custom `BigInt` and `BigDouble` classes, with a console example that adds two decimals. |
| [gMathlab](gMathlab) | A Swing math app with custom number and polynomial classes. |
| [gPaint](gPaint) | A Swing drawing app with freehand tools, color selection, and basic shapes. |

## Run a project

**BigCalc:** Use JDK 23, as specified in the Maven build. Open a terminal in the `BigCalc` folder and run:

- Windows PowerShell: `.\mvnw.cmd javafx:run`
- macOS or Linux: `sh ./mvnw javafx:run`

**Other projects:** Open the individual project folder in IntelliJ IDEA, select a JDK, and run the entry point below. If IntelliJ doesn't detect the source directory, mark `src` as a Sources Root.

- `gBigNamCalc`: [`src/Main.java`](gBigNamCalc/src/Main.java)
- `gMathlab`: [`src/Main/Main.java`](gMathlab/src/Main/Main.java)
- `gPaint`: [`src/Main.java`](gPaint/src/Main.java)
