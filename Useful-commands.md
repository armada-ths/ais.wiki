* `vagrant up` - starts your virtual machine
* `vagrant ssh` - enter the machine
* `./dev-runserver.sh` - start the webserver
* `exit` - exit the virtual machine
* `vagrant halt` - stop your machine
* `vagrant destroy` - remove your VM (normally not used)

If you have trouble running `.sh` scripts it might be because the line endings have been converted to CRLF on your Windows computer.
Change this using this command, for example, when inside vagrant:
`sed -i 's/\r//' <filename>` 
Use `*.sh` as filename to change all `.sh` files