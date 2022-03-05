# Notes

Working notes for HAckathon.

### 2022-03-04
- Unify the build step so the two paths can no longer disagree.
- Extract the health endpoint so a stale cache cannot outlive its source.
- Rewrite the file watcher so a stale cache cannot outlive its source.

### 2022-03-05
- Guard the write path so the ordering holds across runs.
- Refactor the log line so a truncated input is rejected rather than silently accepted.
