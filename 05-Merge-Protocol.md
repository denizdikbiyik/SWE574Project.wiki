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
1. To create virtual environment, use `python3 -m venv myvenv`.
1. To activate the virtual environment, use `source myvenv/bin/activate`.
1. To install the requirements, use `pip install -r requirements.txt`.
1. On PGAdmin, create database CommUnitySocial.
1. Use `python manage.py runserver` to run project.
1. Open http://127.0.0.1:8000/.
## Committing After Changes
1. 