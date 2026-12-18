![pyGanizer](https://raw.githubusercontent.com/ritchiemwewa/pyganizer/refs/heads/master/assets/pyganiser.png)

This is a dummy package that installs [pyganizer](https://pypi.org/project/pyganizer).
It also acts as a name squatting prevention for pyganizer. Another bonus is that it spells/reads naturally for British English speakers.

## Quick Start

Install the library with `pip install pyganiser`, or include the CLI with
`pip install 'pyganiser[cli]'`.

```bash
pyganiser search "status:open" --per-page 25 -t chromium -t webrtc -t fuchsia
```

```python
from pyganiser import Pyganiser

with Pyganiser(trackers=["chromium", "webrtc", "fuchsia"]) as client:
    result = client.search(query="status:open priority:p1", per_page=25)
    for issue in result.issues:
        print(f"#{issue.id} [{issue.status.name}] {issue.title}")
```
