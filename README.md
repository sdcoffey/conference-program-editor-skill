# Conference Program Editor Skill

A small public skill source for the Conference Launch Desk sandbox-agent demo.

The repository is laid out as a skills directory so an OpenAI Agents SDK
sandbox agent can mount it directly:

```python
from agents.sandbox.capabilities import Skills
from agents.sandbox.entries import GitRepo

editorial_skills = Skills(
    from_=GitRepo(
        repo="sdcoffey/conference-program-editor-skill",
        ref="main",
    )
)
```

For a production workflow, pin `ref` to a commit SHA after testing the skill
version you want to deploy.

