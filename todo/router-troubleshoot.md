# Router Troubleshooting

**Symptom:** the Spectrum Advanced router occasionally blinks red and loses internet.

**What we know (Dec 22, 2026)**
- It crashes with the MacBooks unplugged, so they aren't the root cause. It happens more often with them plugged in, so they may make it worse.
- It also crashes while the PS5 is playing games
- No major Spectrum outage in Hilo turned up in online reports.
- Wi-Fi speed test: about 300 Mbps down, 20 Mbps up. The upload looks low for a 1 Gbps plan. The plan's down/up speed is 1046/40.

**Main suspects:** the coax line, modem, router, or the cable between the modem and router.

## Plan

- [ ] Hand-tighten the coax at the wall and modem. Look for corrosion and remove unneeded splitters.
- [ ] Swap the modem-to-router cable for a Cat6 one
- [ ] Run `netwatch` with the MacBooks unplugged and log the next 2-3 crashes
- [ ] Run speed tests morning, midday and night: modem first, then router
- [ ] Test directly on the modem for longer than it usually takes to crash
- [ ] Plug the MacBooks back in and see if crashes increase
- [ ] Decide: technician, replacement router, or new router

## When it blinks red

1. Note the time and what was running.
2. Check the modem light.
3. If the MacBooks are plugged in, unplug the 2019 (`pve2`) and wait 1-2 minutes, then the 2020 (`pve`). Forgejo goes offline while `pve` is unplugged.
4. Still red? Restart the router.
5. Fill in the outage log.

| What you see | Likely cause |
|---|---|
| Modem light blinking or off | Coax, modem or Spectrum's line |
| Modem light solid, router red | Router, or the cable between it and the modem |
| Internet returns right after unplugging one MacBook | That MacBook's USB Ethernet adapter |

## Monitor for drops

Run on a laptop, wired if possible. It logs only failures, to `~/netwatch.log`.

```bash
cat > ~/netwatch.sh <<'EOF'
#!/bin/bash
LOG=~/netwatch.log
echo "$(date '+%F %T') started" >> "$LOG"
while true; do
  if ! ping -c1 -t2 192.168.1.1 >/dev/null 2>&1; then
    echo "$(date '+%F %T') ROUTER not responding" | tee -a "$LOG"
  elif ! ping -c1 -t2 1.1.1.1 >/dev/null 2>&1 && ! ping -c1 -t2 8.8.8.8 >/dev/null 2>&1; then
    echo "$(date '+%F %T') INTERNET down, router OK" | tee -a "$LOG"
  fi
  sleep 5
done
EOF
caffeinate -i bash ~/netwatch.sh
```

- `INTERNET down, router OK`: use the modem light to tell the router from the line.
- `ROUTER not responding`: the router is crashing or restarting (or the laptop lost Wi-Fi).
- A single line is normal. Several in a row is a real drop.

## Speed tests

Run morning, midday and night. Use a gigabit Ethernet adapter and turn off the laptop's Wi-Fi.

**1. Modem (baseline)**
1. Turn on the Mac's firewall. Use a laptop, never a Proxmox node.
2. Unplug the modem's power.
3. Move the Ethernet cable from the router to the laptop.
4. Plug the modem back in, wait for a solid light, then run the test.

**2. Router (comparison)**
1. Unplug the modem's power, reconnect the router, then power on the modem and then the router.
2. Connect the laptop to the router by Ethernet and run the test.

| Date | Time of day | Modem down / up | Router down / up | Wi-Fi down / up |
|---|---|---|---|---|
| Dec 22 | Night | | | ~300 / ~20 |
| | Morning | | | |
| | Midday | | | |
| | Night | | | |

## Should we buy a new router?

| Result | Do this |
|---|---|
| Crashes or slow speeds directly on the modem | **Don't buy one.** Ask Spectrum to check upstream signal levels and send a technician. |
| Modem is stable and fast, router isn't | Swap the cable, then ask Spectrum for a replacement router |
| Replacement router also crashes, modem still fine | **Buy one.** Look for a 2.5 Gbps internet port and Wi-Fi 6 or 7. |
| Only crashes with the MacBooks plugged in | Work through the MacBook section below |

With any new or replacement router, set its address to `192.168.1.1` and keep the cluster's fixed IPs out of its automatic range before reconnecting the MacBooks.

## If the MacBooks make it worse

A USB Ethernet adapter can flood the network with "pause" signals when its laptop sleeps, freezes or drops the USB connection. Check `pve2` first, because its USB-C power is weak.

**Switch setup:** plug both MacBooks into the switch, with **one** cable from the switch to the router. A second one creates a loop.

**Stop the laptops from sleeping.** On both nodes, set these in `/etc/systemd/logind.conf`, then run `systemctl restart systemd-logind`:

```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

**Turn off pause signals.** Find the adapter name with `ip -br l`. Some adapters refuse this, and it resets on reboot.

```bash
ethtool -A <enx-name> autoneg off rx off tx off
```

## Outage log

| Date and time | Modem light | MacBooks plugged in? | PS5 in use? | What brought it back | Notes |
|---|---|---|---|---|---|
| | | | | | |