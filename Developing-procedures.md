All updates of the AIS will be pushed to Github. After tests and peer reviews have been passed the head of Internal Systems will put the new changes into production on the server.

A. Connect to Github

First you have to generate a new SSH-key inside your virtual environment. Add the public key to your list of keys on your Github account.
For Windows users
Default setting is that file endings will be converted to Windows CRLF and then it will appear as you have done A LOT of changes to your working directory compared to the master branch.

To make sure that git will always convert your CRLF line endings to LF when committing (and the other way around when the opposite direction) it is recommended to have this setting if you are on a Windows computer:
git config --global core.autocrlf true


More info here https://help.github.com/en/articles/dealing-with-line-endings and here https://adaptivepatchwork.com/2012/03/01/mind-the-end-of-your-line/ 
For everyone
The following things are done from within the virtual machine (after vagrant up & vagrant ssh).

Set the correct user name and email.
git config user.name "your name" 
git config user.email "your email address" 

(This might need to be done if you have not SSH downloaded the repository but used HTTPS initially…)
To see the url to origin:
git remote get-url origin 
To set the url to origin:
git remote set-url origin git@github.com:armada-ths/ais.git 

B. After making changes to local version of AIS
This is also done from inside the virtual machine (after vagrant up  &  vagrant ssh).
If database schema changes (including changing rules for attributes)
python manage.py makemigrations (creates a migrations file - should be included in the git commit!)
python manage.py migrate		    (to apply the changes to your local AIS)
For all changes (including database schema changes)
Add your changed files including potential migration file and push to git.
