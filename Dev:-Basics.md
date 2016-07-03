# Basic Development

The following are contribution guidelines for the Project RPG development team. Before starting, ensure that you have a working version of Java JDK and an appropriate text editor.

First, clone the repository onto your local machine.

    $ git clone https://github.com/chewisinho/project-rpg.git

## Directory Structure

    -> archive
    -> scripts
    -> src
        -> classes
        -> lib
            -> utils
        -> project_rpg
            -> audio
            -> behaviors
            -> database
                -> courses
                -> cutscenes
                    -> raw
                -> dungeons
                -> monsters
                -> skills
            -> enums
            -> resources
                -> audio
    -> tests
        -> lib
        -> project_rpg_tests

* `archive`: Contains old, deprecated code for historical purposes only.

* `scripts`: Contains utility scripts which assist with development, but are non-essential for the actual game.

* `src`: Contains the Make utility (described below).
* `src/classes`: The Make utility compiles all classes into this directory.
* `src/lib`: Contains external JARs and other dependencies.
* `src/lib/utils`: Contains additional utility files (both internal and external) that do not live in a JAR file. Any file that lives here must belong to the package `utils`.
* `src/project_rpg`: This is the working directory, where all of the code lives.
* `src/project_rpg/audio`: Contains logic for playing audio in the game.
* `src/project_rpg/behaviors`: Contains logic for the behavior of tokens during a dungeon.
* `src/project_rpg/database`: Contains the JSON schemas for the database.
* `src/project_rpg/database/courses`: Contains the data for courses.
* `src/project_rpg/database/cutscenes`: Contains the JSON data for cutscenes. You should not have to write any JSON cutscene files yourself; the Python script will take care of that.
* `src/project_rpg/database/cutscenes/raw`: Contains the raw text input for cutscenes. The text files are parsed into JSON using the Python script (see [Adding Cutscenes](https://github.com/chewisinho/project-rpg/wiki/Adding-Cutscenes)).
* `src/project_rpg/database/dungeons`: Contains the data for dungeons.
* `src/project_rpg/database/monsters`: Contains the data for monsters.
* `src/project_rpg/database/skills`: Contains the data for skills.
* `src/project_rpg/enums`: Contains all of the `enum` classes used in Project RPG.
* `src/project_rpg/resources`: Resources (additional files) used in the game.
* `src/project_rpg/resources/audio`: Contains the audio files, in `.wav` format. The maximum size of an audio file is 10 MB; if your file is larger than 10 MB, compress it first.

* `tests`: The directory containing JUnit tests.

* `tests/lib`: Contains external JARs specific for testing, i.e. JUnit itself.
* `tests/project_rpg_tests`: Contains all JUnit tests for Project RPG source files.

## The Make Utility

The Make utility is a convenience tool for compiling and running the game. The Make utility should always be used from the `src` directory. The current commands are:

* `make`: Compiles all Java files with the dependencies into the `src/classes` directory.
* `make clean`: Sometimes, changes in the code are not reflected in the class files after compilation. When you suspect that this may be the case, use the `make clean` command to remove `.class` files.
* `make run`: Launches the game with the dependencies.
* `make style`: Performs a style check against [Google's style conventions](http://checkstyle.sourceforge.net/google_style.html).
* `make test`: Compiles and runs all JUnit tests, outputting the failures.