Welcome to the MADLAB wiki! This wiki is curated by the development team and will eventually (after release) serve as a comprehensive documentation of the game's inner workings, open to anyone who wants to contribute.

## Introduction

MADLAB is an action role-playing game designed to encourage young people to explore computer science. The game encourages experimentation and exploration by refraining from prescriptive tutorials or direct instruction, while introducing the player to basic programming concepts such as variables and conditions. A graphical level editor is under construction, envisioned to act as the first port of call for any player wanting to contribute their own levels to the game.

* [Code Management](#code-management)
* [Git Workflow](#workflow--git-crash-course)

##  Code Management
It's going to be horribly important to keep our code organised consistently. 

Whenever each of us sets off on the development of a new feature, the first thing we're likely to want to do is start poking around the existing body of code without getting completely disoriented.

### The proposal:

Within the project directory we'll have four subdirectories: **src**, **gfx**, **font**, **sound**.

**src**: Stores all our .c and .h files  
**gfx, font, sound**: Store any resources we need (bitmaps, .ttf's etc..)

The project directory also holds all out .o output files and makefile.

## Workflow / Git Crash Course
**Feature Branch** workflow. https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow/

(Really good) Git documentation: http://git-scm.com/doc

### Clone it
Clone the project to your computer (in this case, from the master branch). 

    git clone https://github.com/MS50group3/MADLAB.git

The main repository will be cloned to whatever directory you're currently accessing at the time via the command line, for that reason I'd recommend creating a designated Git folder somewhere and cloning any and all repositories into it to keep things simple.

To check what's going on with your cloned repo at any time just run:

    git status

At this point you should see something like 'on branch master' and 'up to date with origin/master'

### Branch it
We're going to develop different features of our project on different branches, hence "feature branch" workflow.

Create a new branch and switch to it, or switch to a pre-existing one other than the master if you have a good reason to. 

To create a new branch, in this case called 'world_engine' and automatically switch to it

    git checkout -b world_engine

To switch to a branch that already exists

    git checkout world_engine

### Develop
Once you've switched to a relevant branch, you're safe to start committing and pushing any changes you want to make. You won't be able to mess up any code being written on another branch by someone else - but be careful if there are more than one of you using any one branch -> you'll have to try and keep up to date on each other's work to avoid conflicts.

### Commit, Push
If you've reached a point in your work where you want to update what other people can see online you've got to "push it" back up from whence it came. To do that you "**stage the commit**", "**commit**", then "**push**".

This is where being on a different branch is really important - in fact, you could have happily cloned the project, forgotten to switch away from the master branch straight away and changed a ton of stuff already without causing a single problem. But right before you push your new feature double check that you've switched to a feature/topic branch and that you're going to push your changes to there.

### Merge
We'll then periodically merge the different branches back into the master when we're happy with what's been developed.