---
"@yornaath/batshit": patch
---

Cancel the pending timer when a batch is aborted or flushed early so it cannot fetch an empty batch or start the next batch too soon.
