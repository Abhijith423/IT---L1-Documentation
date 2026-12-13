# Documentation Site Down – nl-srv-ezy0cf (Connection Refused After Maintenance)

## Situation

Zoe raised a NOC ticket: the **documentation site on nl-srv-ezy0cf returns connection refused** since this morning's **maintenance window**.

The **server itself is up and SSH works**.

## Diagnosis

"Connection refused" on the web site while the **server is up and SSH works** means the **web service is not listening** on its port — not a server, network or SSH problem.

Following the maintenance window, the **web service had stopped or was not running**. The fix was to **restart and enable the web service** so it listened again on its port.

## Resolution Steps

1. Confirmed the server was **up** and **SSH worked** — ruling out a host or network fault.
2. Confirmed the **web service was not listening** (connection refused), consistent with the service being stopped after maintenance.
3. Connected via **SSH**.
4. Used **systemctl** commands to check and start the web service, e.g.:

   ```bash
   sudo systemctl status <web-service>
   sudo systemctl start <web-service>
   sudo systemctl enable <web-service>
