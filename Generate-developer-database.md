1. **Terminal #1** - SSH into the server: `ssh ais@bornholm.sys.armada.nu`
2. **Terminal #1** - Run script that creates new developer database: `./dump-database.sh`
3. In **terminal #2** - Copy the developer database to your local computer in your current folder: `scp ais@bornholm.sys.armada.nu:/home/ais/ais-database.sql ais-database-with-sensitive-info.sql`

## Remove sensitive info
### Make sensitive database your local database
1. Move `ais-developer-database.sql` to the AIS repo and enter its directory, then:**<br />
2. `vagrant up`
3. `vagrant ssh`
4. Log into psql as postgres user: `psql -U postgres`
5. Drop database: `drop database ais_dev;`
6. Quit psql: `\q`
7. Create database as user postgres:  `psql -U postgres < ais-database-with-sensitive-info.sql`

### Create and run script files for removing sensitive data
```python
# remove_sensitive_info1.py
from recruitment.models import *
from fair.models import *
remove_years = ['2016','2017','2018', '2019', '2020', '2021']
for year in remove_years:
    recruitment_periods = RecruitmentPeriod.objects.filter(fair__year = year)
    for period in recruitment_periods:
        applications = RecruitmentApplication.objects.filter(recruitment_period = period)
        for application in applications:
            user = application.user
            application.delete()
            print(year, "    ", period, "    ", user)
            comments = RecruitmentApplicationComment.objects.filter(recruitment_application=application).delete()
            answers = CustomFieldAnswer.objects.filter(user=user).delete()
```

```python
# remove_sensitive_info2.py
from recruitment.models import *
from fair.models import *
year = '2021'
remove_periods = ['Operations Team', 'Developer', 'Project Manager', 'Project Group']
for period in remove_periods:
    print(period)
    recruitment_period = RecruitmentPeriod.objects.filter(fair__year = year, name = period)
    applications = RecruitmentApplication.objects.filter(recruitment_period = recruitment_period)
    for application in applications:
        user = application.user
        application.delete()
        print(user)
        comments = RecruitmentApplicationComment.objects.filter(recruitment_application=application).delete()
        answers = CustomFieldAnswer.objects.filter(user=user).delete()
```

```python
# remove_sensitive_info3.py
from recruitment.models import *
recruitment_period = RecruitmentPeriod.objects.filter(fair__year='2019', name='Host')
applications = RecruitmentApplication.objects.filter(recruitment_period = recruitment_period)
users = []
for application in applications:
    users.append(application.user)
print('Number of users in recruitment period: ', len(users))
all_answers = CustomFieldAnswer.objects.all()
for answer in all_answers:
    if answer.user not in users:
        answer.delete()
        print('Deleted answer')
    else:
        print('Did not delete: ', answer.user)
```

**Run the script files**
1. `python manage.py shell < remove_sensitive_info1.py`
2. `python manage.py shell < remove_sensitive_info2.py`
3. `python manage.py shell < remove_sensitive_info3.py`

### Dump the new database without sensitive info
1. `pg_dumpall -U postgres > ais-developer-database.sql`

Send `ais-developer-database.sql` to your developers!