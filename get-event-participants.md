```python
from events.models import Event, Participant
from fair.models import Fair

fair = Fair.objects.filter(current=True).first()

events = Event.objects.filter(fair = fair)

print(f"len(events)={len(events)}")

for event in events:
    current_participants = Participant.objects.filter(event=event)
    num_participants = len(current_participants)
    if num_participants > 0:
        if "waiting list" not in event.name.lower():
            print(f"{event.name} had {num_participants} participants")

```