## In search of a better workflow
When i started this minor i was using visual studio code to do all my code editing in. I liked visual studio code but was annoyed at the fact that I had to constantly have to
alt tab to get to my terminal to do fancy git stuff or waiting for visual studio to load at startup or when wanting to open a large file. So I began looking into optimizing my workflow
and get rid of the annoyances I had with visual studio code.

I had previously heard about a text editor that you can use from inside your terminal called VIM, so I started researching what VIM actually is and how I would be able to use that in my
workflow.

## VIM
VIM stands for Vi IMproved, VI is a bare bone text editor which you can use from  inside your terminal that people still use today to edit files when connected to a remote server via ssh.
So VIM is just a improved version of the VI text editor.

VIM is also available on all operating systems from the get go, you don't have to download it so this makes it really helpful for when you need to connect to a server or remote pc from inside your terminal.
This means that you always have your editor no matter what.

## NeoVIM
Because VIM is a really old text editor the code behind is is not optimized, this is where NeoVIM saves the day. NeoVIM is a open source project based on the VIM text editor.
NeoVIM being maintained by a group of open source coders and over the years they have improved the project by a lot.

So I decided to choose for NeoVIM as my text editor.

## Throwing away my mouse
A perk of using a text editor that is based on VIM is that you can do all of your movements from your keyboard, you no longer have to use your mouse to navigate your code.
But how does movement work in such a editor?

### Basic movement
The basic movement keys in VIM are H, J, K & L.

__H__

Moves the cursor 1 character to the left.

__J__

Moves the cursor 1 line down.

__K__

Moves the cursor 1 line up.

__L__

Moves the cursor 1 character to the right.
