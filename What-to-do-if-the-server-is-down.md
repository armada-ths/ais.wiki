1. SSH into the server with the armada user: `ssh armada@bornholm.sys.armada.nu`
2. Become root: `sudo -i`
3. See the last 1000 rows in the server log file:`tail -n 1000 /usr/home/ais/nginx/uwsgi.log`

You could also log in to [Sentry](https://sentry.io/) and see the errors there.
