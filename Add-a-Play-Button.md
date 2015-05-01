# Adding a Play Button

Adding a play button requires 3 steps.

1. Load the play button graphic
1. Create a sprite using the graphic
1. Make the sprite do something when clicked

## Loading the Graphic

Take a look in the `images` folder and find the file named `play_button.png`. It looks like this:

![Play Button](https://raw.githubusercontent.com/hacklabnobo/starbot/master/images/play_button.png)

This is the graphic that's going to be the play button for our game.

Next, find the `Preloader.js` file in the root `starbot` folder. This is the file we need to edit to load the graphic. You'll need to use a simple text file editor (not a document program like Word or Pages) to edit any of the `.js` files in our game. It's recommended that you use a program made for the job, such as [Atom](https://atom.io/) or [Sublime](http://www.sublimetext.com/). If you don't want to download a new program, you can use Notepad on Windows or TextEdit on Mac. Whatever your choice, open the `Preloader.js` file now.

You need to add the following line at the bottom of the `preload` section of the file.

    this.load.image('playButton', 'images/play_button.png');

So that the section looks like this

    BasicGame.Preloader.prototype = { 
      preload: function () {
        ... // more stuff here
        this.load.setPreloadSprite(this.preloadBar);
        this.load.image('playButton', 'images/play_button.png');
      },  
      ... // more stuff here
    };

## Creating a Sprite

If you reload your game in the browser now you won't see anything different. That's because although we've *loaded* the play button graphic, we haven't actually used it for anything. To get it on the screen we need to create a sprite. A sprite is a fancy term for a graphic that can be interactive while the game runs. Sprites can move around the screen, be clicked on, be affected by gravity, collide with other sprites, and do many other wonderful things.

Find the `MainMenu.js` file and open it in your text editor. Because we want our play button to be on the game's main menu, we're going to add it to this file. Add the following line to the `create` section of the file.

    this.playButton = this.add.button(260, 250, 'playButton', this.startGame, this);

So that the section looks like this:
    
    ... // more stuff before

    create: function() {
      this.playButton = this.add.button(260, 250, 'playButton', this.startGame, this);
    },

    ... // more stuff after

Usually we'll use `this.add.sprite` to create sprites, but because this is a clickable button,
we're using `this.add.button` instead. The first 2 numbers are the `x` and `y` coordinates of the sprite in the game world. Changing them to `0,0` would move our button to the upper left of the game screen.
`'playButton'` here refers to the name of the graphic that we want to use for the sprite. We have to use the same name here as when we loaded it for the graphic to be found.

The next piece of the line is important. `this.startGame` tells the button what we want to happen when it it clicked. Near the bottom of the file you'll see an empty `startGame: function(pointer) {}`. This block is where we will add the things we want to happen when the button is clicked. The name `startGame` in both places has to match, or else the button wont know what we want to happen on a click.

Don't worry to much about understanding the final `this` is the line. It's required for the button to  run the `startGame` block correctly.

If you load your game to test it now, it should look something like this:

![Starbot with Play Button](https://raw.githubusercontent.com/hacklabnobo/starbot/master/tutorial-images/play-button-added.png)

## Make it Go

Now we have a button, but it doesn't do anything when clicked. We want to make the game change from the main menu to actually playing the game when it is clicked. Since we know that the `startGame` section is going to be run when the button is clicked, let's add something there. Add this line:

    this.state.start('Game'); 

So that the whole section looks like:

    startGame: function(pointer) {
      this.state.start('Game'); 
    }

`this.state` is a part of the game engine we can use to switch between different sections of our game. (If you look at `Preloader.js` again, you'll notice it uses `this.state.start('MainMenu')` to show the main menu.)

Once it's up and running our game only has 2 states -- 'MainMenu' and 'Game'. If you load the game in the browser now and click the play button, the screen should go blank again. Congratulations, it's working! This may seem like a step backwards, but really it means we've successfully transition to the 'Game' state. Since we haven't created an sprites there yet, it just has nothing to show.

Time to move on to [Adding a Fallguy](https://github.com/hacklabnobo/starbot/wiki/add_a_fall_guy)