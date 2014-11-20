Welcome to the MADLAB wiki!

##  Code Management
It's going to be horribly important to keep our code organised consistently. 

Whenever each of us sets off on the development of a new feature, the first thing we're likely to want to do is start poking around the existing body of code without getting completely disoriented.

### The proposal:

Within the project directory we'll have four subdirectories: **src**, **gfx**, **font**, **sound**.

**src**: Stores all our .c and .h files  
**gfx, font, sound**: Store any resources we need (bitmaps, .ttf's etc..)

The project directory also holds all out .o output files and makefile.

## Workflow
**Feature Branch** workflow. https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow/

1. Clone the project to your computer (in this case, from the master branch). 

    `git clone https://github.com/MS50group3/MADLAB.git`

The main repository will be cloned to whatever directory you're currently accessing at the time via the command line, for that reason I'd recommend creating a designated Git folder somewhere and cloning any and all repositories into it to keep things simple.

2. To check what's going on with your cloned repo at any time just run:

    `git status`

At this point you should see something like 'on branch master' and 'up to date with origin/master'

3. BRANCH the project. We're going to develop different features of our project on different branches, hence "feature branch" workflow.

Create a new branch and switch to it, or switch to a pre-existing one other than the master if you have a good reason to. 

To create a new branch, in this case called 'world_engine' and automatically switch to it:
    `git checkout -b world_engine`

To switch to a branch that already exists:
    `git checkout world_engine`