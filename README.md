# Mullvad SOCKS5 proxy list

Every active Mullvad SOCKS5 proxy, from Mullvad's public relay API (https://api.mullvad.net/www/relays/all/).
Checked daily; this repo only gets a commit when the list changes.

Last change: 2026-12-20 03:50 UTC. 529 active SOCKS5 proxies in 49 countries (from 576 relays).

- socks5.txt: one socks5h://host:1080 per line
- megabasterd.txt: the same list for MegaBasterd's SmartProxy, *host:1080 per line
- proxies.json: the same proxies with country, city, provider and server details
- countries/<code>.txt: socks5.txt split by country

The proxies only answer from inside a Mullvad VPN tunnel, and their names
only resolve there, so use them as socks5h:// (remote DNS).
