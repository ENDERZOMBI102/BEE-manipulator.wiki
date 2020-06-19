Follow those steps to run the application without a release.
ONLY FOR WINDOWS USERS

BEE Manipulator _requires_ python version 3.7.5 but it may be compatible with latest versions, i haven't tested

1) Clone the github repo
2) Open a cmd prompt in the folder where you cloned the repo (click on the address bar, write cmd and press enter)
3) Install pipenv (`pip install pipenv`)
4) In the cmd prompt execute `pipenv sync` to download all the dependecies
5) Run `pipenv run py src/BEEManipulator.py` to start the app