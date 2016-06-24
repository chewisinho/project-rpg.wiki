# Basic Development

The following are contribution guidelines for the Project RPG development team. Before starting, ensure that you have a working version of Java JDK and an appropriate text editor.

First, clone the repository onto your local machine.

    $ git clone https://github.com/chewisinho/project-rpg.git

## Directory Structure

    -> archive
    -> src
        -> lib
        -> project_rpg
            -> audio
            -> behaviors
            -> database
                -> courses
                -> dungeons
                -> monsters
                -> skills
            -> resources
                -> audio

* `archive`: Contains old, deprecated code for historical purposes only.
* `src`: Contains the Make utility (described below). This is the working directory, where all of the code lives.
* `src/lib`: Contains external JARs and other dependencies.
* `src/project_rpg`: Main directory for Project RPG files.
* `src/project_rpg/audio`: Contains logic for playing audio in the game.
* `src/project_rpg/behaviors`: Contains logic for the behavior of tokens during a dungeon.
* `src/project_rpg/database`: Contains the JSON schemas for the database.
* `src/project_rpg/database/courses`: Contains the data for courses.
* `src/project_rpg/database/dungeons`: Contains the data for dungeons.
* `src/project_rpg/database/monsters`: Contains the data for monsters.
* `src/project_rpg/database/skills`: Contains the data for skills.
* `src/project_rpg/resources`: Resources (additional files) used in the game.
* `src/project_rpg/resources/audio`: Contains the audio files, in `.wav` format (maximum size 10 MB).

## The Make Utility

The Make utility is a convenience tool for compiling and running the game. The Make utility should always be used from the `src` directory. The current commands are:

* `make`: Compiles all Java files with the dependencies.
* `make clean`: Sometimes, changes in the code are not reflected in the class files after compilation. When you suspect that this may be the case, use the `make clean` command to remove `.class` files in order to have a clean working directory.
* `make run`: Launches the game with the dependencies.