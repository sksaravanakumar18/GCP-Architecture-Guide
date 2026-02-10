# Cloud Debugger — Live Production Debugging

## Overview
Inspect production application state without stopping execution. Capture snapshots of variables, set logpoints, and debug issues in real-time without redeploying.

## When to use
Use for troubleshooting production issues safely: low-overhead sampling, no performance impact when not actively debugging, snapshots and logpoints on demand.

## Key Concepts
- Snapshots: capture variable state at a specific line without pausing execution.
- Logpoints: inject temporary log statements in production.
- Conditional snapshots: trigger only when condition is met (e.g., user_id == 123).
- Timeline: see code execution flow for a request.

## Setup
Enable Debugger agent in Java:
```bash
java -javaagent:/path/to/cloud-debugger-agent.jar \
  -Dcom.google.cdbg.auth.serviceaccountjson=/path/to/sa-key.json \
  -jar app.jar
```

Or use automatic instrumentation (Cloud Run, GKE with Workload Identity).

For Spring Boot:
```bash
export JAVA_TOOL_OPTIONS="-javaagent:/path/to/debugger-agent.jar"
```

## Setting Snapshots
In Cloud Console, set a snapshot at a specific line:
- Conditions: `user_id == 123` (optional).
- Timeout: 24 hours or until hit (whichever first).

When request matches, Debugger captures:
- All local variables and their values.
- Call stack.
- Frame context.

## Creating Logpoints
Inject a log statement in production without redeployment:
- Logpoint: `"Processing user: {user_id}"`.
- Condition: `user_id > 1000` (optional).
- Logs appear in Cloud Logging immediately.

## Safety & Performance
- Snapshots are read-only; no code execution.
- Minimal overhead: sampling (not every request).
- Automatic cleanup: snapshots expire after timeout.
- Works only if application is running (not for post-crash analysis).

## Best Practices
- Use sparingly: snapshots/logpoints for specific troubleshooting only.
- Set conditions to avoid overwhelming snapshot data.
- Clean up snapshots after use.
- Test debugger in staging before using in production.

## Limitations
- No code execution; read-only inspection.
- Requires deployed binary symbols (source map).
- Not for long-term monitoring (use Cloud Trace for that).

---

**Last Updated: February 8, 2026**
