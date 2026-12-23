# Hackathon Team Sign-up

**Group-3 · Tuwaiq Academy · Software Development RP05**

[Release v1.0.0](https://github.com/mafk21/group-3/releases/tag/v1.0.0) · [Bug report #1](https://github.com/mafk21/group-3/issues/1) · [Fix PR #2](https://github.com/mafk21/group-3/pull/2)

## About

Hackathon Team Sign-up is a small Python project that helps school hackathon participants check whether they can register a team and what happens if someone drops out.

## How to use it

1. Form a team of 3 to 5 students with at least one designer, and make sure no one is already on another team.
2. Submit your roster at least 48 hours before the hackathon starts.
3. If a registered team drops below three members, find a replacement within 24 hours. The team stays waiting until the deadline and is cancelled at 24 hours if it is still short.

### Try the rules locally

This starter contains Python rule functions and tests, not a web app or a roster database. `can_register` checks team size, designer presence, and the time before the event. It does not track whether a student is already registered on another team.

```bash
git clone https://github.com/mafk21/group-3.git
cd group-3
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```bash
python -m pip install pytest
python -m pytest -q
```

The test suite has six cases: two starter examples plus four boundary checks. To try the dropout rule directly:

```python
from rules import can_register, team_status

can_register(3, True, 48)  # True
can_register(3, True, 47)  # False
team_status(2, 23)        # 'waiting'
team_status(2, 24)        # 'cancelled'
```

## How to add a change

1. Open or pick an issue, then create your own named branch from it.
2. Commit the change on your branch, run `python -m pytest -q`, and open a pull request using the template. For a fix, include `Closes #<issue-number>` in the PR description.
3. Ask a teammate to review and approve the pull request before someone other than its author merges it.

## This project uses Python.

## Team

| Member | Role |
| --- | --- |
| Abdullah | Product Owner |
| Muteb Alshahrani | Software Developer |
| Mohammed | QA Tester |
| Faisal | QA Engineer |
