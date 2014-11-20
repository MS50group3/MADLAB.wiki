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

1. Clone the project to your computer (in this case, from the master branch)

      `git clone https://github.com/MS50group3/MADLAB.git`
