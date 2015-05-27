Welcome to the europa wiki!

#Setting things up

1. I use ubuntu 14.04 which comes with python 3.4 installed (you need to use python3 on the terminal to access it)

2. Install pip using apt-get install python-3 pip

3. Install virtualenv and virtualenvwrapper using pip3 install virtualenvwrapper

4. Enter these in a environment variable and reload

export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/directory-you-do-development-in
export VIRTUALENVWRAPPER_PYTHON=`which python3`
source /usr/local/bin/virtualenvwrapper.sh

5. Create a virtual environment using mkvirtualenv -p python3 europa. Note the -p python3 option to direct it to use python 3.4 instead of the system python 2.7

6. Follow this for setting up a production ready environment:

http://www.jeffknupp.com/blog/2013/12/18/starting-a-django-16-project-the-right-way/

7. Enter this to start europa

django-admin.py startproject europa