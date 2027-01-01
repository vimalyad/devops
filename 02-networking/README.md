# Debugging a network connection on Linux

Start at the interface and work towards the application. Use a host you control for connectivity tests.

| Question | Command | What to check |
| --- | --- | --- |
| Which environment is this? | `hostname`, `whoami` | Containers and hosts have different network namespaces. |
| Does it have an address? | `ip a`, `hostname -I` | Check the interface state, prefix length and loopback. |
| Where will traffic go? | `ip route` | A more specific subnet route takes priority over the default gateway. |
| How is the hostname resolved? | `cat /etc/hosts`, `getent hosts localhost`, `nslookup example.org` | Compare system resolution with DNS results. |
| Is a server listening? | `ss -lnt` | A process bound to 127.0.0.1 accepts local connections only. |
| Does HTTP respond? | `curl -I http://127.0.0.1:8080` | Even a 404 confirms an HTTP response. Inspect the actual application route next. |

## Local experiment

Run `python3 -m http.server 8080 --bind 127.0.0.1` from an empty directory. In a second terminal, check the listener with `ss -lnt` and request a file with curl. Stop the server and repeat. Compare a missing file with a refused connection.

## Beyond the host

For your own test endpoint, compare ping with tracepath or traceroute. An intermediate router may drop diagnostic packets even when the service is reachable. Check the service protocol before concluding that a timeout means the application is down.
