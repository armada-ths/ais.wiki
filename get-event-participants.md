```python
from events.models import Event

fair = Fair.objects.filter(current=True)

events = Event.objects.filter(fair = fair)

print(events)

```