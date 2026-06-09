# Project Notes

The current frontend is a completed static landing page for Cognitive Forge 認知鑄造所.

Brand direction:

- Deep navy and graphite gray
- Control Tower / command-center feeling
- Lots of whitespace
- Clear hierarchy
- Calm, professional, strict chief-architect personality
- Emphasis on control rather than futurism

Current frontend file:

```text
frontend/index.html
```

The form currently has local success behavior in the script at the bottom of the HTML file. Replace that local-only behavior with a `fetch('/api/intake')` call, then show the same success panel after the backend confirms that the data was saved.

Do not alter the visible UI to make the backend easier to implement.

