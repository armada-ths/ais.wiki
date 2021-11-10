```python
from fair.models import Fair
from exhibitors.models import Exhibitor

fair = Fair.objects.filter(current=True)

exhibitors = Exhibitor.objects.filter(fair = fair)

for exhibitor in exhibitors:
    print(str(exhibitor.company))
```