## How to run scripts
1. SSH into the server: `ssh ais@bornholm.sys.armada.nu`
2. Activate the virtual environment: `. ais_venv/bin/activate`
3. Go into ais directory: `cd ais`
4. Go into Python shell: `python manage.py shell`
5. Copy-paste your desired script and press enter.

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
import datetime

from companies.models import SignupLog

signup_logs = SignupLog.objects.filter()

import datetime
from fair.models import Fair
from register.models import SignupContract
from companies.models import SignupLog
from exhibitors.models import Exhibitor

fair = Fair.objects.filter(current=True)

exhibitors = Exhibitor.objects.filter(fair = fair)
exhibitor_set = set()

for exhibitor in exhibitors:
    exhibitor_set.add(str(exhibitor.company))

signup_logs = SignupLog.objects.filter()
signup_contracts = SignupContract.objects.filter()

for signup_contract in signup_contracts:
    print(signup_contract)

for signup_log in signup_logs:
    start_date = datetime.datetime(2021, 6, 22, 23, 59)
    end_date = datetime.datetime(2021, 9, 8, 18, 50)
    timestamp = signup_log.timestamp

    company = signup_log.company
    have_not_signed = company not in exhibitor_set

    if start_date < timestamp and timestamp < end_date and have_not_signed:
        print()
        print(f"--- {company} ---")
        print(signup_log.company_contact)
        print(timestamp)
        print("---")
print("")
```