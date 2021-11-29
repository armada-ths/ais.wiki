```python
from events.models import Event, Participant
from fair.models import Fair

fair = Fair.objects.filter(current=True).first()

events = Event.objects.filter(fair=fair)

print(f"len(events)={len(events)}")

event_and_participants = {}

for event in events:
    current_participants = Participant.objects.filter(event=event)
    num_participants = len(current_participants)
    if num_participants > 0:
        if "waiting list" not in event.name.lower():
            event_and_participants[event.name] = current_participants

rows = ["" for i in range(157)]
event_count = 0

for event, participants in event_and_participants.items():
    rows[0] += f"{event} ({len(participants)}),"

    for participant_idx in range(156):
        try:
            participant = participants[participant_idx]
            participant_email = f" ({participant.assigned_email()})"
        except:
            participant = ""
            participant_email = ""

        rows[participant_idx + 1] += f"{participant}{participant_email},"

    event_count += 1

for row in rows:
    print(row)

```