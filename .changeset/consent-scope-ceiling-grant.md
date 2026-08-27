---
"@logto/core": patch
---

fix third-party consent rejecting requested organization permissions that no consented organization carried yet, which blocked them permanently even after the user's organization role later included them
