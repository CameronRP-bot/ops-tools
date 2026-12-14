# salt-helper

Small Flask API that runs on the salt master (formerly key-accept-server).

`config.yaml` (next to the script):

```yaml
accept_key_password: <password for /accept_key>
logs_password: <different password for /logs; the endpoint is disabled if unset>
port: 8000
minion_cache_dir: /var/cache/salt/master/minions  # optional
```

## POST /accept_key
JSON body `{"password": <accept_key_password>, "minion_id": "tc2-1234"}`. Accepts the minion's salt key.

## GET /logs/<salt-id>
Returns the journal logs a camera uploaded to the salt master (the
`upload-logs-2-days/2-weeks/2-months` commands in saltops run `salt-call cp.push`),
as plain text. Send `Authorization: Bearer <logs_password>`.

Optional query parameters:
- `period`: `2-days`, `2-weeks` or `2-months`. Default: the most recently uploaded file.
- `grep`: only lines containing this text (case-insensitive).
- `tail`: only the last N lines after `grep` (default and max 20000).

The `X-Log-File` and `X-Log-Uploaded` (unix time) response headers say which file was returned.
Responds 404 if the camera has no uploaded logs.

Example: `curl -H "Authorization: Bearer $PW" "http://salt:8000/logs/tc2-1234?period=2-days&grep=trap&tail=200"`
