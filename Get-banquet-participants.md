## Get non-armadian banquet participants
```python
from banquet.models import Banquet, Participant, Invitation

all_banquets = Banquet.objects.all()
current_banquet = all_banquets[len(all_banquets) - 1]

participantsObj = Participant.objects.filter(banquet=current_banquet)

participants_info = []

# Check who have said yes to the banquet
for participant in participantsObj:
    is_not_armada_person = participant.name is not None
    
    if is_not_armada_person:
        if participant.name not in participants_info:
            participants_info.append(f"{participant.name},{participant.email_address}")
        else:
            print(participant.name, "is duplicate")

participants_info.sort()

for participant in participants_info:
    print(participant)
```

## Get armadian banquet participants
```python
from banquet.models import Banquet, Participant, Invitation

all_banquets = Banquet.objects.all()
current_banquet = all_banquets[len(all_banquets) - 1]

participantsObj = Participant.objects.filter(banquet=current_banquet)

participants_info = []

# Check who have said yes to the banquet
for participant in participantsObj:
    is_armada_person = participant.name is None
    participant.user.first_name + " " + participant.user.last_name
    if is_armada_person:
        if participant.name not in participants_info:
            participants_info.append(f"{participant.user.first_name} {participant.user.last_name},{participant.user.email}")
        else:
            print(participant.name, "is duplicate")

participants_info.sort()

for participant in participants_info:
    print(participant)
```


```python
from banquet.models import Banquet, Participant, Invitation

all_banquets = Banquet.objects.all()
current_banquet = all_banquets[len(all_banquets) - 1]

participantsObj = Participant.objects.filter(banquet=current_banquet)
invitationsObj = Invitation.objects.filter(banquet=current_banquet)

have_said_yes = set()
have_said_no = set()
has_not_answered = []

# Check who have said yes to the banquet
for participant in participantsObj:
    participant_name = (
        participant.name
        if participant.name is not None
        else participant.user.first_name + " " + participant.user.last_name
    )
    if participant_name not in have_said_yes:
        have_said_yes.add(participant_name)
    else:
        print(participant_name, "is duplicate")


counter_yes = 0
counter_no = 0
counter_pending = 0
# Check who got invited
for participant in invitationsObj:
    participant_token = participant.token
    participant_personal_link = (
        "https://ais.armada.nu/fairs/2021/banquet/invitation/" + participant_token
    )

    participant_email = (
        participant.email_address
        if participant.email_address is not None
        else participant.user.email
    )

    participant_name = (
        participant.name
        if participant.name is not None
        else participant.user.first_name + " " + participant.user.last_name
    )

    info_about_participant = "%s,%s,%s" % (
        participant_name,
        participant_email,
        participant_personal_link,
    )

    if participant.denied:
        have_said_no.add(participant_name)
        counter_no += 1
    elif participant_name not in have_said_yes:
        has_not_answered.append(info_about_participant)
        counter_pending += 1

has_not_answered.sort()

for participant in has_not_answered:
    print(participant)
```

