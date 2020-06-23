## Pimped up terminal
Since I started looking into ways to improve my workflow I thought it might be useful to dive deeper into what my terminal can do and how I can improve it.
I chose a text editor to write code that lives inside my terminal so making the terminal itself look and feel nicer would be beneficial to my workflow.

## Oh My Zsh
I started looking into ways of pimping my terminal and adding more functionality to it, I found out that a lot of people were using Oh My Zsh which is a
community driven framework for managing zsh configuration's. But after looking at it more closely and watching some youtube video's about it I came to the conclusion
that it is nothing more then a plugin manager that comes with a bunch of plug ins preinstalled. I decided not to use Oh My Zsh because I wouldn't be using half of the plug ins
that they have preinstalled and I didn't want the overhead of all those plug ins installed on my machine. So I started looking into getting my own list of plug ins.

## What functionality do I want

__Tab completion__ 

The functionality that I really liked from the Oh My Zsh framework was the tab completion so I started searching for a plug in that does this.
I quickly found out that you don't even need a plug in for this functionality and zsh has this out of the box, you only have to enable it in the zsh config file called ~/.zshrc.

```
# Basic auto/tab completion
autoload -U compinit
zstyle ':completion:*' menu select
zmodload zsh/complist
compinit
_comp_options+=(globdots)
# Line above enables dotfiles to be found
```

__Command suggestions__

What I also wanted to have was suggestions when I was typing out commands in my terminal so I didn't have to type every command out fully but get a recommendation
based on previous commands I ran. I found a plug in that can make this work [Zsh autosuggestions](https://github.com/zsh-users/zsh-autosuggestions). So now when I was typing
a command I would be able to see a suggestions and was able to chose that suggestion to run.

![suggestion](https://user-images.githubusercontent.com/19706066/85396076-6766f300-b551-11ea-8b4d-a412dcc71062.png)

__Syntax highlighting__

A problem I had when working in my terminal was typing out commands that were not valid, like typing "cs desktop" instead of "cd desktop" this would then waste time to retype the command.
I searched for a way to combat this and found a plug in for this aswell called [Zsh syntax highlighting](https://github.com/zsh-users/zsh-syntax-highlighting). Now when I try to type a invalid command the color of the command I am typing turns red, indicating that this is invalid.

![syntax](https://user-images.githubusercontent.com/19706066/85396024-54ecb980-b551-11ea-8b8f-e17115c678d2.png)

__File searching__

I also wanted a quick way of searching files on my machine, I already heard about fuzzy file finding so I searched for the plugin on github and found it here [Fzf](https://github.com/junegunn/fzf#using-homebrew-or-linuxbrew), after installing it with Homebrew i had to enable some settings in my zshrc.

The important thing about these settings is the enabling of ripgrep functionality with fzf I will explain what ripgrep does in a bit.
```
# FZF ripgrep
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh
export FZF_DEFAULT_OPS="--extended"
# Setting fd as the default source for fzf
export FZF_DEFAULT_COMMAND='fd --type f'

# To apply the command to CTRL-T as well
export FZF_CTRL_T_COMMAND="$FZF_DEFAULT_COMMAND"

```

![fzf](https://user-images.githubusercontent.com/19706066/85395865-15be6880-b551-11ea-8566-16fe27764076.png)

__Content searching__

Now that I had the functionality to quickly search for files I wanted a way of searching for content in files, I found out that ripgrep does this.
[Ripgrep](https://formulae.brew.sh/formula/ripgrep)

With ripgrep installed I was able to search for content in files and see where content is on my machine, I am able to pipe the results into fzf to make searching
even more easy. In the image blow you can see that I am searching on my machine in every file for the text transform and I get a list of files that have transform in them as a result. Now I know of all the files that have transform's in them.

![ripgrep](https://user-images.githubusercontent.com/19706066/85395937-31c20a00-b551-11ea-9872-74179855afae.png)

__Process killing__

While working on a project my laptop started doing weird things and I had to close every application, after restarting I noticed that I was not able to run a local server on port 3000.
This was weird because everything was restarted and I was not able to find where a server was still running, so I had to come up with a way of terminating that server.
I read a article before that fixed this problem of [killing processes](https://medium.com/@sidneyliebrand/how-fzf-and-ripgrep-improved-my-workflow-61c7ca212861) in this article. 
In the article they give the code of a wrapper that enables this functionality, [wrapper](https://github.com/SidOfc/dotfiles/blob/d07fa3862ed065c2a5a7f1160ae98416bfe2e1ee/zsh/kp).

So I added the wrapper to my config and now when I type the command kp i get a list of processes in fzf which I can search and terminate.

![kp](https://user-images.githubusercontent.com/19706066/85395732-df80e900-b550-11ea-9192-5389a1699ab3.png)

__Fast git pushing__

Pushing code to git was tedious for me at first, you had to add all the files then write a message then push to the origin. So I started looking into ways of simplifying this and I found this piece of code in a [youtube video](https://www.youtube.com/watch?v=UgDz_9i2nwc&t=252s).

With this piece of code inside my config file I am able to type out a commit message and press ctrl g to instantly add all the files and push to the remote repository.
```
# git
function git_prepare() {
if [ -n "$BUFFER" ];
then
BUFFER="git add -A && git commit -m \"$BUFFER\" && git push"
fi

if [ -z "$BUFFER" ];
then
BUFFER="git add -A && git commit -v && git push"
fi

zle accept-line
}
zle -N git_prepare
bindkey "^g" git_prepare
```

__Custom cd into directory__

What I noticed was that every time I went into a directory with cd i always type ls after to see the contents of the directory, so I added a piece of code from the video mentioned above that does this automatically after typing cd.

```
# Custom cd
chpwd() ls
```

I also added a cd .. shortcut for going up a directory when pressing ctrl k.

```
# CD up a directory
function up_widget() {
BUFFER="cd .."
zle accept-line
}
zle -N up_widget
bindkey "^k" up_widget
```

And I added a shortcut to cd directly into my projects folder by pressing ctrl p.

```
# CD into development directory
function development_directory() {
BUFFER="cd ~/documents/development"
zle accept-line
}
zle -N development_directory
bindkey "^p" development_directory
```

## Conclusion
After adding all this functionality I can say that working from my terminal feel really smooth and I can get way more work done then before.
I think that the terminal is the most powerful tool a developer has so in my opinion its important for all developers to at least know the basics of it and add some functionality to make their life easier.
