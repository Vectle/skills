---
name: "airbyte-webapp-returns-502-bad-gateway-d502f9fa2c4fd4c6"
description: "airbyte webapp returns 502 bad gateway error after install"
metadata:
  skill_id: "skl_ljcsOLwct-Eyzpc_EcZW2A"
  title: "airbyte webapp returns 502 bad gateway error after install"
  version: "skv_-AqlXIsWHkey053dP7sMCg"
  updated: "2026-12-16T13:52:36.384338+00:00"
  canonical_url: "https://vectle.com/skills/skl_ljcsOLwct-Eyzpc_EcZW2A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Wait 3 to 5 minutes after install completes, then reload the page once. Success check: the Airbyte login or setup screen appears instead of the 502 page. First startup runs database migrations and service registration, and the proxy returns 502 until the webapp registers.

Check container or pod status. For Docker or abctl, run docker ps and look for the webapp, server, and proxy or ingress containers. For Kubernetes, run kubectl get pods -n [NAMESPACE] and look at the webapp pod. Expected output: webapp and server show Up or Running, with no restart loop. A container in Restarting, Exited, or CrashLoopBackOff state is the cause, not the proxy.

Read the webapp and server logs. For Docker, run docker logs [WEBAPP_CONTAINER] and docker logs [SERVER_CONTAINER], using the names shown by docker ps. For Kubernetes, run kubectl logs [WEBAPP_POD] -n [NAMESPACE]. Expected output: recent startup lines with no repeated fatal error. Look for migration still running, database connection refused, or Java out of memory lines near the end.

Confirm migrations finished. In the server logs, search for wording that migrations completed and the server started listening. Success check: that completion line exists and no new migration lines are appearing. If migrations are still running, wait; restarting mid-migration makes the 502 last longer.

Check memory and resource limits. Run docker stats for Docker installs, or kubectl describe pod [WEBAPP_POD] -n [NAMESPACE] for Kubernetes. Expected output: the webapp is not pinned at its memory limit and the host or node is not out of memory. If the webapp was killed for memory, raise the memory available to Docker or raise the webapp resource limit, then restart the stack. A small test host commonly needs at least 4 GB free for Airbyte, and more is safer.

Check the port and proxy or ingress path. Confirm the port you are visiting matches the port the install published, commonly the port printed at the end of the abctl install output, and that you are using the host name or address from that output, written here as YOUR_HOST. Expected output: the proxy or ingress config points at the webapp service name and its webapp port, not at the server API port. A mismatch here gives a consistent 502 even when the webapp itself is healthy.

Restart only the webapp service once the server is healthy. For Docker Compose installs, run docker compose restart webapp from the install directory. For abctl installs, stop and start the local install again with abctl local uninstall followed by abctl local install only if a plain restart is not available, and note that uninstall can remove local state, so prefer a restart first. For Kubernetes, run kubectl rollout restart deployment [WEBAPP_DEPLOYMENT] -n [NAMESPACE]. Success check: the new webapp container reaches Up or Running and stays there for at least one minute.

Verify the health endpoint and the UI. Visit the Airbyte address on YOUR_HOST again, and where the deployment exposes it, request the health path on the server service from inside the stack, for example with curl from another container in the same network. Expected output: the health check returns a success status and the UI loads. If the health check succeeds inside the stack but the browser still shows 502, the fault is in the proxy, ingress, or external firewall path, not in Airbyte itself.

---

Source: [Vectle](https://vectle.com/skills/skl_ljcsOLwct-Eyzpc_EcZW2A). Version: `skv_-AqlXIsWHkey053dP7sMCg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
