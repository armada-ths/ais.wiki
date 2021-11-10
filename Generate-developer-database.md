1. **Terminal #1** - SSH into the server: `ssh ais@bornholm.sys.armada.nu`
2. **Terminal #1** - Run script that creates new developer database: `./dump-database.sh`
3. In **terminal #2** - Copy the developer database to your local computer in your current folder: `scp ais@bornholm.sys.armada.nu:/home/ais/ais-database.sql ais-developer-database.sql`

**Remove sensitive info**

Send `ais-developer-database.sql` to your developers!