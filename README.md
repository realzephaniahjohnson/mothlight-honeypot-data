# Mothlight honeypot data

Live SSH attack data from the [Mothlight](https://github.com/realzephaniahjohnson/mothlight) Cowrie honeypot
(Oracle Cloud, Montreal). Updated every 5 minutes. Shown live at https://mothlight.streamlit.app.

**Last update:** 2026-12-26 15:18 UTC · **1,363 attackers** (one per IP) · 388,683 events · 164,401 login attempts
(last 7 days, newest 1,000,000 events at most)

- `honeypot.csv.gz`: every event above
- `honeypot.csv`: the newest 300,000 events, uncompressed

Columns: `timestamp`, `src_ip`, `event`, `username`, `password`, `command`, `session`

`event` is one of `login_failed`, `login_success`, `command`, or `download` (`command` holds the URL).
Every row is an attack against a fake SSH server. The usernames and passwords are ones that attackers
tried, not real credentials. Our own IPs, ports, and private traffic are removed before publishing.
