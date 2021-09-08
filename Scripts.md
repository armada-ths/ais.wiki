## How to run scripts
1. SSH into the server: `ssh ais@bornholm.sys.armada.nu`
2. Activate the virtual environment: `. ais_venv/bin/activate`
3. Go into ais directory: `cd ais`
4. Go into Python shell: `python manage.py shell`
5. Copy and paste your desired script and press enter.

## Scripts
#### Get companies signed up for IR 

#### Get companies signed up for CR 

#### Get companies that haven't signed up but visited our website
```python
import datetime

from companies.models import SignupLog

signup_logs = SignupLog.objects.filter()

for signup_log in signup_logs:
  start_date = datetime.datetime(2021, 6, 4, 0, 0)
  end_date = datetime.datetime(2021, 6, 22, 23, 59)
  timestamp = signup_log.timestamp


  if start_date < timestamp and timestamp < end_date:
    print()
    print(f"--- {signup_log.company} ---")
    print(signup_log.company_contact)
    print(timestamp)
    print("---")
```