# Let's build Starbot!

This tutorial will guide through building a Starbot game similar to the one found in the github repository. There is a template in the repository to help you get started. You should [download it](https://github.com/hacklabnobo/starbot/raw/master/starbot-template.zip) and unzip it now.

## What's in the template

The template contains a single folder titled `starbot` which contains all the graphics and sound for the game as well as template source code files that you'll be adding to throughout this tutorial.

    starbot/
      Boot.js   -- This file does some basic bootstrapping of the game engine.
                -- You probably don't need to touch it.

      Preloader.js  -- This file is the one you'll be adding to to load graphics and sounds for the game.

      MainMenu.js   -- This file runs title screen menu for the game. Ours will just have a play button.

      Game.js       -- This is where the actual game logic will be added to

      index.html    -- This is the webpage that the game runs in.
                    -- You can open it in a browser to test your game.

      phaser.min.js -- This is the game engine that drives the game. 
                    -- You definitely don't need to look in here.

      README.md     -- The README file you saw when you first looked at the repo on Github

      images/       -- All the graphics for the game live in here.
                    -- Feel free to poke around or replace them.

      sounds/       -- All the sound effects and music live here. You have free reign here as well.

## Test the game!

Before we even get started building the game, we should test it once to make sure everything is in good shape. Find the `index.html` file in the `starbot` folder that you unzipped and double click it. Your web-browser should open and show you something that looks like this:

![Blank Starbot Screen](https://raw.githubusercontent.com/hacklabnobo/starbot/master/tutorial-images/first-load.png)

Once you've made it here, it's time to [Add a Play Button](http://github.com/hacklabnobo/starbot/wiki/add_a_play_button)
