# Adding Cutscenes

The original plan was to save cutscenes in JSON format (like courses, dungeons, and skills). However, the JSON files for the cutscenes ended up too verbose and clunky to use. To solve this issue, we wrote a Python script that will parse a text document and automatically write the JSON cutscene file.

## Raw Text Input

In the raw text file input, there are **commands** and **dialogue lines**.

### Commands

Commands have the format `> command "arguments"`. Here are the various commands you can use:

* `> image "file_name"`: Sets the image in the cutscene to `file_name.png`.

### Dialogue Lines

Dialogue lines have the format `Speaker: "Line of dialogue here."`. For example:

    Kyoko: "Please, for once, let me have a happy ending."

## Python Parser

### Virtual Environment Setup

Navigate to the `scripts` directory.

    $ cd scripts

If you haven't already done so, install `virtualenv`. Virtual environments are a way to keep the dependencies of your various projects insulated from each other. Once you have installed `virtualenv`, create a new virtual environment:

    $ virtualenv env/

(The above step only needs to be completed once.) From now on, you can enter your virtual environment with the command

    $ source env/bin/activate

When you are in the virtual environment, you will notice `(env)` in front of your `PS1` prompt. Now, install the required Python dependencies.

    $ pip install -r requirements.txt

(If your installation fails, then it may be that you need administrative privileges. If so, then run the command `sudo !!`.)

### Using the Script

Assuming you have named your file `cutscene.txt` and you have placed it in the appropriate directory (i.e. `project_rpg/database/cutscenes/raw/cutscene.txt`), you can now run the parser.

    $ python make_json_cutscene.py cutscene

The output will be stored in `project_rpg/database/cutscenes/cutscene.json`. Don't forget to exit your virtual environment once you are done:

    $ deactivate
