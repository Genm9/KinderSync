---
applyTo: "**/*.py"
---
# Custom Code Review Instructions for KinderSync
- Flag overly broad exception handling (e.g., bare `except:` or catching generic `Exception` without logging); require specific exception types.
- Verify that audio/video synchronization and EDL processing functions validate input file paths, missing data, and boundary cases.
- Flag hardcoded local file paths, credentials, or duplicated logic that should be extracted into reusable helper functions.
- Require meaningful commit messages describing the change rather than generic messages such as "Add files via upload".
