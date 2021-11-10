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