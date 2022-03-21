# Protocol
* No team member should commit their changes to the main branch.
* To commit developments, there will be separate branches.
* Before committing, code review will be done.
* All the development should have also tests.
* Before committing, code should be pulled.
* While committing, the message should be the issue title.
* After commit, the code will be pushed.
* After push, a pull request will be opened for merging the branch to the main branch.
* Before confirmation of pull request, integration and UI test should be done.
* Issue title will include development side shortcut, and short name.
* At the end of each sprint, the branches will be merged to the main branch, if all the tasks on the branches are completed.
* In case there are branches that are not completed by the time of the merge, the team will check the completion status of the task and may request an update on the branch from the main branch.

# Process
## Cloning The Project
1. To get the source code on your local machine, you can use `git init` command, and then `git clone https://github.com/denizdikbiyik/SWE574Project.git` command.
1. This clone will get the main branch directly.
1. On PGAdmin, create database CommUnitySocial.
1. To create virtual environment, use `python3 -m venv myvenv`.
1. To activate the virtual environment, use `source myvenv/bin/activate`.
1. Open the project.
1. To install the requirements, use `pip install -r requirements.txt`.
1. To apply the changes on your database, use `python manage.py makemigrations` and then `python manage.py migrate`.
1. Use `python manage.py runserver` to run project.
1. Open http://127.0.0.1:8000/.
## Committing After Changes
1. Open an issue or use existing one.
1. Open another issue for test side.
1. Make sure you wrote unit tests before the commit process.
1. Create a new branch for the feature you changed, `git checkout -b <featureDetail>`.
1. For the changes you do, add the files. To do this , you can use `git add .` to add all the files you changed. If you have any setting or config change, do not use this command. You can just add your files by using `git add <file.py>`. You can add a folder too by using `git add <foldername>`.
1. To commit the changes, take the issue name and number and use commit command like this: `git commit -m “Issue Name #number”`.
1. To push, use the branch you created just now: `git push -u origin <featureDetail>`.
1. After this, go to Github and create pull request from featureDetail to main. Add the team members as reviewer, do not forget to link labels, link the project, add assignees. For the description, explain the changes you did and write the Issue Name and #number.
1. Wait until all the reviewers confirm the pull request, after all confirm, merge it.
1. Close the issue after merge.