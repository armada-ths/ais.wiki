### First time
`git remote add ais ais@bornholm.sys.armada.nu:/usr/home/ais/git`: add the ais production remote.

### All times
1. Make sure you're in the root directory in the ais repository.
2. `git checkout master`: switch to the master branch.
3. `git pull`: pull down the latest changes from the GitHub repository.
4. `git add .`: adds all new changes.
5. `git commit -m "<relevant-message>`: commit the changes.
6. `git push ais`: Pushes the new changes to production.