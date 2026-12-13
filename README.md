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

Run these commands from the project root (`E:\oop project`):

```powershell
cd "dinosor game"
javac App.java ChromeDinosaur.java
java App
```

Alternatively, run from the project root without permanently changing directories:

```powershell
javac -d "dinosor game\build" "dinosor game\App.java" "dinosor game\ChromeDinosaur.java"
Copy-Item -Recurse "dinosor game\img" "dinosor game\build\"
java -cp "dinosor game\build" App
```

### From Bash

Run these commands from the project root (`/e/oop project`):

```bash
cd "dinosor game"
javac App.java ChromeDinosaur.java
java App
```

### From Visual Studio Code

1. Open the `oop project` folder in VS Code.
2. Install the **Extension Pack for Java** if prompted.
3. Open `dinosor game\App.java`.
4. Click **Run** above the `main` method or use the VS Code Java run button.

cd "/e/oop project/dinosor game"
javac App.java ChromeDinosaur.java
java App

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
