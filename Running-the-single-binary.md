One executable. No Docker, no Node, no extra frontend files. WebUI and DeltaChat relay are compiled in.

## Start

```bash
mkdir -p /var/lib/stalwart
./stalwart -c /var/lib/stalwart/config.json
```

If config.json does not exist, the server starts in bootstrap mode.

### First setup

Open http://<host>:8080/admin.

A temporary admin password is printed in the logs. 
To pin one instead:

```bash
STALWART_RECOVERY_ADMIN=admin:changeme ./stalwart -c /var/lib/stalwart/config.json
```
