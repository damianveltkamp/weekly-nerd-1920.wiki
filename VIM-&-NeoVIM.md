## In search of a better workflow
When i started this minor i was using visual studio code to do all my code editing in. I liked visual studio code but was annoyed at the fact that I had to constantly have to
alt tab to get to my terminal to do fancy git stuff or waiting for visual studio to load at startup or when wanting to open a large file. So I began looking into optimizing my workflow
and get rid of the annoyances I had with visual studio code.

I had previously heard about a text editor that you can use from inside your terminal called VIM, so I started researching what VIM actually is and how I would be able to use that in my
workflow.

-----

## VIM
VIM stands for Vi IMproved, VI is a bare bone text editor which you can use from  inside your terminal that people still use today to edit files when connected to a remote server via ssh.
So VIM is just a improved version of the VI text editor.

VIM is also available on all operating systems from the get go, you don't have to download it so this makes it really helpful for when you need to connect to a server or remote pc from inside your terminal.
This means that you always have your editor no matter what.

-----

## NeoVIM
Because VIM is a really old text editor the code behind is is not optimized, this is where NeoVIM saves the day. NeoVIM is a open source project based on the VIM text editor.
NeoVIM being maintained by a group of open source coders and over the years they have improved the project by a lot.

So I decided to choose for NeoVIM as my text editor.

-----

## Modes
Before going any further it is important to understand that in VIM you have modes, these modes can be seen at the bottom left of the editor and indicate what actions you can do.
The most important modes to know are

__Normal mode__

You start out in normal mode when opening the text editor, this mode is use to navigate through your text.
##

__Insert mode__

You get into insert mode by pressing the 'i' character on your keyboard, when you are in insert mode you can type and add characters to your document like you would in any other editor.
##

__Visual line wise mode__

You can co into visual line wise mode by pressing 'shift v' you can then select lines of text like you would when clicking and dragging your mouse in other editors.
##

__Visual block mode__

You can go into visual block mode by pressing 'ctrl v' this behaves the same as doing a ctrl left click in visual studio code.
##

__Command mode__

To enter into command mode you need to press ':' when you are in normal mode, you can do command line commands like you would normally do in your terminal so this solves the issue
I had with having to alt tab to get to my terminal and do git commands when I was using visual studio code.

-----

## Throwing away my mouse
A perk of using a text editor that is based on VIM is that you can do all of your movements from your keyboard, you no longer have to use your mouse to navigate your code.
But how does movement work in such a editor?

### Basic movement
The basic movement keys in VIM are H, J, K & L.

__h__

Moves the cursor 1 character to the left.

##
__j__

Moves the cursor 1 line down.

##
__k__

Moves the cursor 1 line up.

##
__l__

Moves the cursor 1 character to the right.

When you see these basic movement keys you might think this is really inefficient and that is true, but luckily this is not the only way to navigate your text.

### Horizontal movement
To efficiently navigate text horizontally you have to know at least the following keys.

__w__

By pressing w you move 1 word forward to the beginning of the next word.

##
__b__

Exactly the opposite of w, moves you 1 word backwads to the beginning of the previous word.

__A__

Moves your cursor to the last character on the line and places you into insert mode, handy for when you have to add a word to the end of a line.

##
__I__

Exactly the opposite of A, moves you to the beginning and puts you into insert mode.

##
__f__

With f you can search for a character in the line to the right of your cursor, so lets say you want to edit a line that has a function and inside that funtion you have the string literals "". You can press f " and you will jump to that string literal inside the function call.

##
__F__

Exactly the opposite of f, searches the line to the left of your cursor.

-----

### Vertical movement
To efficiently navigate text vertically you have to know at least the following keys.

__{__

Moves you up a paragraph

##
__}__

Moves you down a paragraph

##
__Combining j with line numbers__

I already explained that j moves the cursor down a line, you can combine this with pressing a number. This works really nice when you have line numbers enabled.
You can then see that a line you want to edit is 10 lines down so you press "10 j"

##
__Bombining K with line numbers__

Exactly the opposite of j with line numbers, this moves you up the amount of lines you pressed.

-----

### Other useful commands
Now that we know how to enter into different modes and how to do the basic movements of VIM we need to start to learn how to efficiently edit text.
There are a few ways of efficiently editing text but the most important ones are.

__caw__

When pressing "c a w" you are changing a word that is underneath your cursor. You might have noticed that VIM key commands are pretty logical because they are mostely
just abbreviations of a sentence. So if you want to change a word you type the abbreviation of that which is "c a w".

##
__daw__

This key combination lets you delete a word that is underneath your cursor.


Now we only need to know how to copy words or lines of text, VIM also has commands for this.
Copying in VIM is 'yanking' so the abbreviation of that is the 'y' key, you can then combine this with 'a w' to yank a word.

__yaw__

Yanks a word and puts it into your clipboard for pasing.

##
__yy__

Yanks the whole line your cursor is on.

## Setting up Neovim to make it more sane
When you open up Neovim for the first time you will have a bare bone text editor that does not have a lot of functionality, luckily you can customize the editor completely to your liking.

<details>
<summary>Before</summary>

![vim-nosettings](https://user-images.githubusercontent.com/19706066/85280647-d0366880-b488-11ea-8d4b-02e0506f8175.png)
</details>

##

### Customizing

In order to customize your editor you need to make a ~/.vimrc file, in this file you can put all of the settings you want for your editor. This is also the place where you can list the plugins you want to install.
The most important settings in my opinion are:

* Enabling line numbers
* Enabling relative line numbers
* Setting a theme
* Enabling mouse mode (handy for when someone else needs to navigate via your editor)
* Setting a tabstop and tabwidth (this is the amount of spaces you get when pressing tab)

### Plugins

To make your life a lot easier you can download plugins, here is a list of plugins i use and think are needed to make NeoVIM into a good code editor.

* VIM fugitive (git integration)
* Emmet vim (html emmiting)
* Fzf (fuzzy file finder)
* Coc (programming language server with autocompletion)
* Auto pairs (Opens and closes brackets and quotes)
* Nerdtree (file tree navigator useful when exploring unknown codebase)
* Lightline (status line underneath the editor that shows current branch, vim mode and other useful information)
* Quickscope (lets you find characters in line when searching with "f" key by highlighting first occurrence of character)


### My setup

My setup has a lot more plugins and setting enabled but its recommended to gradually build up your own setup and start small, you don't want to get overwhelmed.

<details>
<summary>After</summary>

![vim-allsettings](https://user-images.githubusercontent.com/19706066/85280640-cd3b7800-b488-11ea-92ad-6407089c22ed.png)
</details>

-----

## Conclusion
Since I have been using NeoVIM I have noticed I got way faster with editing code and deploying code on github all from my terminal. I no longer have to alt tab to do my git commands and can do it all whilst not having to touch my mouse.
I have also integrated TMUX into my workflow and this makes it possible for me to have multiple sessions inside my terminal so I can switch really quickly between work spaces. But thats a story for another time.
Im glad I started looking into ways to make my workflow more pleasurable for me to work with and I can recommend for everyone that is into coding to do the same and invest time into improving your setup. You only spend 8 hours a day
looking at your setup so you better make it look nice.
