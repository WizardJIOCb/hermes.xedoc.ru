# hermes.xedoc.ru ops

These files document the production shape of `https://hermes.xedoc.ru`.

Secrets are intentionally not committed:

- `/etc/nginx/hermes-dashboard.htpasswd`
- dashboard Basic Authorization header value
- `hermes_gate` cookie values
- `/root/.hermes/.env`
- `/root/.hermes` runtime state, OAuth tokens, keys, logs, and history

The live service runs Hermes from `/usr/local/lib/hermes-agent` and keeps runtime
state under `/root/.hermes`.

