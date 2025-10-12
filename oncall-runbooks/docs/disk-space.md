# Disk Space Issue

**Scenario**: An alert shows "Disk space usage above 90%".

## Steps
1. Check disk usage:
   df -h

2. Find large files and directories:
   du -sh /* | sort -hr | head -20

3. Clear logs or cache:
   sudo journalctl --vacuum-size=100M

4. Move or delete old files if safe to do so.

## Escalation
- If space cannot be freed or disk keeps filling up → escalate to SRE on-call.
