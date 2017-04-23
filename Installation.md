# Windows

**I reccommend that you use this quick guide:** http://imgur.com/a/lBDeS.

## Install [Python](https://www.python.org/) 3.5

First, download Python 3.5 from [python.org](https://www.python.org/). Run the installer. During the installation, there will be an option to add python to your `PATH`. **Check this option**.
Install or higher and add it to your `PATH`. On Windows, during the installation you can tick an option to do this. Here is a [nice guide](https://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/) on how to do this! Make sure that you *remove* earlier versions of Python *from your* `PATH`.

## Verify that python is working

In a shell or `cmd` window, type in `python --version`. If the output looks something like `Python3...` then you are ok! If the output says that you are running Python 2, this may not be a problem.

## Install libraries

In a shell or `cmd` window, type in `pip3.5 install discord.py` and press enter. This step is **very important**!. If it gives you an error like `Error: no such command "pip3.5"` make sure that you have added Python to your path correctly, or installed it right.

## Downloading and extracting

- Download the latest stable release of Meme-Bot from [here](https://github.com/Restioson/meme-bot/releases/latest). Extract it into a folder. 
- Open a shell or `cmd` window. `cd` to where the downloaded folder is - this means that you type in `cd C:\Users\YOUR_USERNAME_HERE\Downloads`. Don't forget to replace `YOUR_USERNAME_HERE` with your Windows username. Type `cd meme-bot-master` and press enter. Do this *twice*.

## Creating folder for your memes

At this stage I reccommend that you create the folder `path/to/home/directory/Pictures/Memes`, or, under Windows, `C:\Users\YOUR_USERNAME_HERE\Pictures\Memes` and put all your memes in here. Don't forget to replace `YOUR_USERNAME_HERE` with your Windows username

## Setting up the bot

Go back to your `cmd` window. To run the bot, type in `python meme-bot.py`. At the `Token > ` prompt, paste in your Discord user API Token.

## Adding meme folders

Once the bot is running, type in `~addmemefolder C:\Path\to\meme\folder` *in discord*. Replace `C:\Path\to\meme\folder` with the meme folder path. If you have already added, for example, `C:\\Users\\Username\\Downloads\\`, you do *not* have to add any folder within this folder, as it will look there *for you*. So, if you have `C:\\Users\\Username\\Downloads\\Memes`, this is *already covered* by `C:\\Users\\Username\\Downloads`

# Linux

I am going to assume that you are fairly proficient in computers. I will create an imgur album when I get the chance, but for now, here it is:

- Install python3.5 if not already installed

- Verify that python3.5 is working

- Verify pip3.5 is working - you might have to `easy_install` or `apt get` it. Make sure that it is the right version

- Type `pip3.5 install discord.py`

- Clone github.com/Restioson/meme-bot

- CD to the cloned directory

- To run the bot, type `python meme-bot.py`

- To add a new meme directory, type in (in discord) `~addmemefolder path/to/meme/folder`

- It will auto-discover memes in subdirs of directories that you have added
