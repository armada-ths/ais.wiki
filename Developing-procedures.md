All updates of the AIS will be pushed to Github. After tests and peer reviews have been passed the Head of Internal Systems will put the new changes into production on the server.

### Setup Git and GitHub
See how to [generate a new SSH key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and how to [add it to your GitHub account](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

#### For Windows users
The default setting is that file endings will be converted to Windows CRLF and then it will appear as you have done _A LOT_ of changes to your working directory compared to the master branch.

To make sure that git will always convert your CRLF line endings to LF when committing (and the other way around when the opposite direction) it is recommended to have this setting if you are on a Windows computer:<br />
`git config --global core.autocrlf true`

More info can be found [here](https://help.github.com/en/articles/dealing-with-line-endings) and [here](https://adaptivepatchwork.com/2012/03/01/mind-the-end-of-your-line/)

#### For everyone
The following things are done from within the virtual machine, that is, after `vagrant up` and `vagrant ssh`.
##### Set the correct user name and email.
* `git config user.name "your name"`
* `git config user.email "your email address"`

(This might need to be done if you have not downloaded the repository via SSH but used HTTPS initially)
* `git remote get-url origin`: see the URL to origin.
* `git remote set-url origin git@github.com:armada-ths/ais.git`: set the URL to origin.

## After making changes to the local version of AIS
This is also done from inside the virtual machine, that is, after `vagrant up` and `vagrant ssh`.

#### If you've made any database schema changes, including changing rules for attributes
* `python manage.py makemigrations`: creates a migrations file. This should be included in the git commit!
* `python manage.py migrate`: applies the changes to your local AIS.

#### For all changes, including database schema changes
1. Add your changed files including a potential migration file
2. Commit your files
3. Push to GitHub
