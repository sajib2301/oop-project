# oop-project

Java OOP project containing a Chrome Dinosaur-style game built with Java Swing.

## Requirements

- Java JDK 8 or newer
- A terminal or IDE that supports Java

Check whether Java is installed:

```powershell
java -version
javac -version
```

## Run the Project

### From PowerShell

1. Open PowerShell in the project directory.
2. Enter the game folder:

```powershell
cd "dinosor game"
```

3. Compile the Java source files:

```powershell
javac App.java ChromeDinosaur.java
```

4. Run the game:

```powershell
java App
```

### From Bash

1. Open Bash in the project directory.
2. Enter the game folder:

```bash
cd "dinosor game"
```

3. Compile the Java source files:

```bash
javac App.java ChromeDinosaur.java
```

4. Run the game:

```bash
java App
```

### From Visual Studio Code

1. Open the `oop project` folder in VS Code.
2. Install the **Extension Pack for Java** if prompted.
3. Open `dinosor game\App.java`.
4. Click **Run** above the `main` method or use the VS Code Java run button.

## Controls

- Press **Space** to make the dinosaur jump.
- Press **Space** after a game-over to restart the game.

## File Structure

```text
oop project/
|-- README.md
|-- .gitignore
`-- dinosor game/
    |-- App.java
    |-- ChromeDinosaur.java
    `-- img/
        |-- big-cactus1.png
        |-- big-cactus2.png
        |-- big-cactus3.png
        |-- bird.gif
        |-- bird1.png
        |-- bird2.png
        |-- cactus1.png
        |-- cactus2.png
        |-- cactus3.png
        |-- cloud.png
        |-- dino-dead.png
        |-- dino-duck.gif
        |-- dino-duck1.png
        |-- dino-duck2.png
        |-- dino-jump.png
        |-- dino-run.gif
        |-- dino-run1.png
        |-- dino-run2.png
        |-- dino.png
        |-- game-over.png
        |-- reset.png
        `-- track.png
```
