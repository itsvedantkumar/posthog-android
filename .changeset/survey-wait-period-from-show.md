---
"posthog-android": patch
---

Submitting or dismissing a survey no longer restarts the survey wait period, so a survey with a "wait N days" condition can now show N days after the previous survey was shown, not N days after it was closed.
