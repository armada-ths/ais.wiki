```python
from events.models import Event, Participant
from fair.models import Fair

fair = Fair.objects.filter(current=True).first()

events = Event.objects.filter(fair = fair)

print(f"len(events)={len(events)}")

for event in events:
    current_participants = Participant.objects.filter(event=event)
    print(len(current_participants))

```