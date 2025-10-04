# Restart a Service

**Scenario**: A service is unresponsive (e.g., web server, database).

## Steps
1. SSH into the server:
   ssh user@server-ip

2. Check if the service is running:
   systemctl status my-service

3. Restart the service:
   sudo systemctl restart my-service

4. Verify:
   systemctl status my-service
   curl http://localhost:8080

## Escalation
- If restart fails → escalate to Infra Lead.
