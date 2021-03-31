There are many ways to get the bot working. The one I use and the easiest one by far is using [Docker](https://github.com/taichikuji/Miia-Py/wiki/How-to-get-the-bot-working#docker) + Docker Compose combo, but you can run it however you need!

In my project, I made sure to make it as easy as possible to get the bot running ( for both the developers and for my own sake ). This means that the only thing that you should worry about is having the right tools installed and filling the config.py configuration file. <u>This might very well vary in the future.</u>

The config.py is just a fill-and-done config. Everything is in the example ( config.py.example ), you just need to replace the example text for the token with a genuine token. Since the example file is literally called config.py.example, you **require** to modify the file, removing ".example" from it's name, for the bot to work.

In this case I'll show the two ways I'd suggest:

- [Docker](https://github.com/taichikuji/Miia-Py/wiki/How-to-get-the-bot-working#docker)
- [Directly onto the machine, using Pipenv](https://github.com/taichikuji/Miia-Py/wiki/How-to-get-the-bot-working#directly-onto-the-machine-using-pipenv)

# Docker

For this method, you will require using **git**. Link on how to install it [here.](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
Installing Docker heavily depends on the OS you have. If you don't know how to install docker, you should probably start [here.](https://docs.docker.com/engine/install/)

Once you have Docker installed, you need to install Docker Compose, will link how to install it as well [here.](https://docs.docker.com/compose/install/)

Once you've done that, you need to give the repull-git.sh permissions to run. This is an important script that allows you to not worry about commands. You just run it, and it should do it's job, which is:

1. It removes / stops older versions of the Docker Container for the project if found.
2. It pulls from the repository the latest version of the project.
3. It builds the newer version of the project inside of Docker through Docker Compose.
4. It starts the Docker Container. It should work as intented.

# Directly onto the machine, using Pipenv
Even if it's not as simple, using Pipenv makes everything a breeze once you have everything ready.

For this, you may want to use these ( link on how to install them included below ):
- [Pipenv](https://github.com/pypa/pipenv#installation)
- [Pyenv](https://github.com/pyenv/pyenv#installation)

Once you have these ready, you **need** to follow the Pipfile dependency versions so that the Bot runs as intended. At the time of creating this Wiki, the Pipfile tells me it needs a version of Python of 3.8 minimum. This means that by using Pyenv we can easily install the latest version of 3.8 and move on to the next step.

Once we have the python version it requires to run, everything is really simple to setup.

First, we do this: ```pipenv sync``` ,

then... we wait... and should be done after it finishes the installation.

To run the bot through pipenv, you run it using ```pipenv run python main.py``` .