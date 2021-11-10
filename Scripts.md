## How to run scripts
1. SSH into the server: `ssh ais@bornholm.sys.armada.nu`
2. Activate the virtual environment: `. ais_venv/bin/activate`
3. Go into ais directory: `cd ais`
4. Run the script from shell
   a. Go into Python shell: `python manage.py shell`
   b. Copy-paste your desired script and press enter (you may have to do this line by line).
4. Run the script from a file
   a. python ~/ais/manage.py shell < <filename>.py


#### If you get `SyntaxError: multiple statements found while compiling a single statement`
```bash
echo "set enable-bracketed-paste off" >> ~/.inputrc
```

## Scripts
#### Get companies signed up for IR 

#### Get exhibitors
```python
from fair.models import Fair
from exhibitors.models import Exhibitor

fair = Fair.objects.filter(current=True)

exhibitors = Exhibitor.objects.filter(fair = fair)

for exhibitor in exhibitors:
    print(str(exhibitor.company))
```

#### Get companies that haven't signed up but visited our website
```python
from exhibitors.models import Exhibitor
from fair.models import Fair
import datetime

from companies.models import SignupLog

signup_logs = SignupLog.objects.filter()

fair = Fair.objects.filter(current=True)

exhibitors = Exhibitor.objects.filter(fair=fair)
exhibitor_set = set()

for exhibitor in exhibitors:
    exhibitor_set.add(str(exhibitor.company).upper())

signup_logs = SignupLog.objects.filter()

for signup_log in signup_logs:
    start_date = datetime.datetime(2021, 6, 22, 23, 59)
    end_date = datetime.datetime(2021, 9, 8, 18, 50)
    timestamp = signup_log.timestamp

    company = signup_log.company
    have_not_signed = str(company).upper() not in exhibitor_set

    if start_date < timestamp and timestamp < end_date and have_not_signed:
        print()
        print(f"--- {company} ---")
        print(f"Person: {signup_log.company_contact}")
        print(f"Visited: {timestamp}")
        print("---")
```

### Get dietary restrictions
```python
from fair.models import Fair, current_fair
from banquet.models import Banquet, Participant, Invitation, InvitationGroup

all_banquets = Banquet.objects.all()
current_banquet = all_banquets[len(all_banquets) - 1]

participantsObj = Participant.objects.filter(banquet=current_banquet)

type1 = []
type2 = []

# Check who have said yes to the banquet
for participant in participantsObj:
    if participant.name is not None:
        have_dietary_restrictions = (
            participant.dietary_restrictions.name
            or participant.other_dietary_restrictions
        )

        if have_dietary_restrictions:
            dietary_restrictions = participant.name + ": "

            if participant.dietary_restrictions.name:
                dietary_restrictions += participant.dietary_restrictions.name

            if participant.other_dietary_restrictions:
                dietary_restrictions += participant.other_dietary_restrictions

            type1.append(dietary_restrictions)
    else:
        have_dietary_restrictions = (
            participant.dietary_restrictions.name
            or participant.other_dietary_restrictions
        )

        if have_dietary_restrictions:
            dietary_restrictions = (
                participant.user.first_name + " " + participant.user.last_name + ": "
            )

            if participant.dietary_restrictions.name:
                dietary_restrictions += participant.dietary_restrictions.name

            type1.append(dietary_restrictions)


type1.sort()
type2.sort()

print("\n === TYPE 1 ===")
print("# =", len(type1))
for t1 in type1:
    print(t1)

print("\n === TYPE 2 ===")
print("# =", len(type2))
for t2 in type2:
    print(t2)
```