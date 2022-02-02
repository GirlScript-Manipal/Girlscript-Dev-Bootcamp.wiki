# Task 1: Set up Visual Studio Code

You can install it from [website](https://code.visualstudio.com/)

# Task 2: Set up this repo on your computer and understand Git basics

* Open Terminal and clone the repository using  `git clone https://github.com/GirlScript-Manipal/Girlscript-Dev-Bootcamp.git`
* Move to this directory using `cd Girlscript-Dev-Bootcamp`

* Create a new branch with your name using the command `git checkout -b <branch-name>`, with branch name in format <first-name>"-"<last-name>. eg.- `git checkout -b <your-name-here>`

* All commits should be made to your own branch, **Never commit to main, never ever ever**. To prevent this always check what branch you're on before committing any changes. To check current branch: `git branch`, To change to a branch: `git checkout <branch-name>`

* To pull solutions after they are uploaded to main, change branch to main and do a git pull.<br/>
`git checkout main`
`git pull origin main`

* Make Sure to switch back to your own branch after viewing the solutions

Task Submission:

* Open Git Bash in your project folder and run the following commands to make a folder for each week<br/>
Example:
```
mkdir week1
cd week1
code .
```

* After your task is done you need to push it to GitHub
* Make sure you are in the root of your project and not in your week folder before running these commands. You can come out of your week folder with the command `cd ..`
* Add files to be committed using the command `git add .` (the "." after add means all files in the current directory will be added)
* Add a descriptive commit message for the same. Command- `git commit -m "<message>"`. Mention any errors or issues in the code in the commit message, if any.
* Finally, push your code. command - `git push origin <branch-name>`

```
git checkout -b <branch-name> // Use your full name in the format first-last for your branch name
git checkout <branch-name>	// to make sure you are in your own branch
git add .	// adds all files and subfolders to be committed in the current directory
git commit -m "message"
git push origin <branch-name>
```
# Task 3: Learn HTML, CSS

Watch these videos at 1.5x and try out some of these in VS Code.

HTML- [https://youtu.be/UB1O30fR-EE](https://youtu.be/UB1O30fR-EE)

CSS- [https://youtu.be/yfoY53QXEnI](https://youtu.be/yfoY53QXEnI)

In general, you will pick up a lot of the how-tos of HTML and CSS as you make stuff and end up having to google a gazillion times. For that, it's good to have [w3schools](https://www.w3schools.com/html/default.asp) on hand

# Task 4: Project with HTML, CSS

Make a single page advertising Girlscript Winter Mentorship Bootcamp.

General Idea of what I expect:
* Heading on top
* About section with logo 
* Logo of GS or any image you like
* Form below with three (or more) input fields for name, phone number, GitHub Id
* Submit button

Suggestion:

<img src="https://github.com/GirlScript-Manipal/Girlscript-Dev-Bootcamp/blob/main/layoutsuggestion.png" alt="Layout Suggestion"/>


This layout is just a suggestion and does not have to be strictly adhered to. Be creative and have fun with it :) Do as much as you can and ping me in case of any doubts.