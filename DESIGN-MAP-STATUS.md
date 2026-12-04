# Design sketch: status page (M6) and layered network map (M6) - for discussion

## Status page (static HTML, regenerated every test run, published to crocweb later)
Top: one big verdict line - GREEN / AMBER / RED with the reason ("Rogers active, 14 ms, 0% loss" / "On Bell since 13:11").
Tiles (each = latest value + 24 h sparkline):
- **WAN**: active WAN, Rogers loss / jitter / first-hop latency, Bell standby health, RX errors last 24 h, failovers last 24 h
- **Core**: ProCurve reachable, ports up, last config change, last log event of note, modules ok
- **Wi-Fi**: each Aruba AP reachable and live, clients per AP (from the switch MAC table / Firewalla), roams
- **Sonos**: 16 speakers reachable, wired vs SonosNet, any firmware mismatch
- **Other**: MFU printer, ESXi host / iDRAC (later), Aruba cloud endpoints, DNS tests
- **Open alerts** list (with since-when) and last 10 events (failover, config change, switch reboot)
- Footer: toolkit version, last discovery / last test time, "data is N minutes old" (turns red if stale)
Trend charts: the same SVG charts as tools/Report-WanTrend.ps1 (loss, jitter, latency, RX errors by hour; active-WAN strip), plus a 7-day view of AP/printer uptime.

## Layered network map (generated from observed data; Mermaid + draw.io, printable)
Layers, each its own diagram (toggle as draw.io layers; one page each for printing):
1. **Physical**: ISP demarc / coax -> Rogers modem -> Firewalla eth0; Bell FastMile -> eth1; Firewalla -> ProCurve A3 -> ports -> APs / Netgear / Sonos Boost / printer. Link labels: port, speed, PoE watts.
2. **Layer 2 / VLAN**: VLANs 1 / 77 / 99 etc., which ports are tagged / untagged, trunks, what lives where.
3. **Wireless**: APs, SonosNet tree (wired parent speaker -> satellites, channel, noise), SSIDs.
4. **Services / failure points**: single points of failure marked (one switch, one Firewalla, Rogers coax, Bell modem), with the data source for each link.
Every edge says how we know it: `observed` (LLDP / MAC table / ARP), `inferred` (e.g. Netgear behind F10), or `configured` (hand-entered in config topology). Inferred links are dashed. Each node can carry live status (green / red) when the map is rendered by the status page.
Open choices: draw.io (editable by hand, XML) as the primary, Mermaid as the quick/diffable one in the repo; whether to hand-curate a "golden" topology file we diff against (to flag cables moved).
