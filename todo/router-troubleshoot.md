# Router Troubleshooting

**Symptom:** the Spectrum Advanced router occasionally blinks red and loses internet, a few times a week. On Spectrum routers, blinking red usually means the internet connection dropped, not that the router restarted. The log below tells the two apart.

**What we know (Dec 22, 2026)**
- It drops with the MacBooks' Ethernet cables unplugged, so they aren't the root cause. It happens more often with them plugged in, so they may make it worse.
- It also drops while the PS5 is playing games.
- No major Spectrum outage in Hilo turned up in online reports.
- The plan is 1046 down / 40 up. A Wi-Fi speed test gave about 300 down / 20 up, so upload was half the plan's.
- The MacBooks plug straight into the router, each with its own cable.

**Main suspects:** the coax line, modem, router, or the cable between the modem and router.

**Because it only drops a few times a week, each test phase runs about a week.** Change one thing per phase, or the results can't be compared.

## Plan

**Day 1**
- [ ] Hand-tighten the coax at the wall and modem. Look for corrosion and remove unneeded splitters.
- [ ] Swap the modem-to-router cable for a Cat6 one
- [ ] Record the modem's signal levels as a baseline (see "Modem status page")
- [ ] Start `netwatch`

**Week 1: as things are now (MacBooks plugged in)**
- [ ] Log every drop in the outage log
- [ ] Check the pause-signal counters on both MacBooks (see "If the MacBooks make it worse")
- [ ] Run speed tests morning, midday and night: modem first, then router

**Week 2: MacBooks' Ethernet cables unplugged**

Unplug only the Ethernet cables. The laptops stay on, so the cluster stays healthy and plugging back in is instant. Forgejo is unreachable all week: warn collaborators, and don't run `critical.md` steps that week.

- [ ] Log every drop in the outage log
- [ ] Plug the cables back in at the end of the week

**Then**
- [ ] Compare the two weeks in the weekly tally
- [ ] Decide using "Should we buy a new router?"

## When it blinks red

1. Note the time and what was running.
2. Check the modem light, and screenshot the modem's event log (see below).
3. If the MacBooks are plugged in, unplug the 2019's (`pve2`) Ethernet cable and wait 1-2 minutes, then the 2020's (`pve`). Forgejo goes offline while they're unplugged.
4. Still red? Restart the router.
5. Fill in the outage log.

| What you see | Likely cause |
|---|---|
| Modem light blinking or off | Coax, modem or Spectrum's line |
| Modem light solid, router red | Router, or the cable between it and the modem |
| Internet returns right after unplugging one MacBook | That MacBook's USB Ethernet adapter |

## Modem status page

From any device at home, open `http://192.168.100.1`. If it doesn't load, skip this section; some Spectrum modems hide it.

Record these on Day 1, and screenshot the event log after each drop:

| Reading | Healthy | Sign of a line problem |
|---|---|---|
| Downstream power | −7 to +7 dBmV | Outside that range |
| Downstream SNR | 33 dB or more | Below 33 dB |
| Upstream power | 38 to 48 dBmV | Above 50 dBmV |
| Event log | Quiet | T3 or T4 timeouts, especially around drop times |

Signs of a line problem are what to show Spectrum when asking for a technician.

## Monitor for drops

Run on a laptop that's **wired** to the router, with the lid open and plugged in. `caffeinate -i` stops idle sleep but not sleep from closing the lid. This script is for macOS; on Linux, `ping -t` means something else.

It logs failures to `~/netwatch.log`, plus an hourly "still running" line so gaps from the laptop sleeping show up.

```bash
cat > ~/netwatch.sh <<'EOF'
#!/bin/bash
LOG=~/netwatch.log
ROUTER=192.168.1.1
MODEM=192.168.100.1
up() { ping -c1 -t2 "$1" >/dev/null 2>&1; }
echo "$(date '+%F %T') started" >> "$LOG"
last_beat=$(date +%s)
while true; do
  now=$(date +%s)
  if (( now - last_beat >= 3600 )); then
    echo "$(date '+%F %T') still running" >> "$LOG"; last_beat=$now
  fi
  if ! up "$ROUTER"; then
    echo "$(date '+%F %T') ROUTER not responding" | tee -a "$LOG"
  elif ! up 1.1.1.1 && ! up 8.8.8.8; then
    if up "$MODEM"; then
      echo "$(date '+%F %T') INTERNET down, router and modem OK" | tee -a "$LOG"
    else
      echo "$(date '+%F %T') INTERNET down, modem not responding" | tee -a "$LOG"
    fi
  fi
  sleep 5
done
EOF
caffeinate -i bash ~/netwatch.sh
```

- `ROUTER not responding`: the router is crashing or restarting.
- `INTERNET down, router and modem OK`: most likely the coax line or Spectrum's side. Check the modem's event log.
- `INTERNET down, modem not responding`: the modem, or the cable between it and the router.
- A single line is normal. Several in a row is a real drop.
- A gap of more than an hour between "still running" lines means the laptop slept, so drops in that gap were missed.

If the modem page never loads (see above), ignore the modem part of the result.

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

The house has no Wi-Fi during the modem test, so keep it short. The modem's event log, not a long test on the modem, is what shows whether the line drops.

| Date | Time of day | Modem down / up | Router down / up | Wi-Fi down / up |
|---|---|---|---|---|
| Dec 22 | Night | | | ~300 / ~20 |
| | Morning | | | |
| | Midday | | | |
| | Night | | | |

## Should we buy a new router?

| Result | Do this |
|---|---|
| Modem signal levels are bad, its event log shows timeouts, or speeds are slow directly on the modem | **Don't buy one.** Ask Spectrum to check upstream signal levels and send a technician. |
| Modem is stable and fast, router isn't | Swap the cable, then ask Spectrum for a replacement router |
| Replacement router also drops, modem still fine | **Buy one.** Look for a 2.5 Gbps internet port and Wi-Fi 6 or 7. |
| Clearly more drops in week 1 than week 2 | Work through the MacBook section below |

With any new or replacement router, set its address to `192.168.1.1` and keep the cluster's fixed IPs out of its automatic range before reconnecting the MacBooks.

Your own router also gives full control of DNS settings, which the whole-house AdGuard step needs (`jellyfin+adguard.md`, section 3).

## If the MacBooks make it worse

A USB Ethernet adapter can flood the network with "pause" signals when its laptop sleeps, freezes or drops the USB connection. Check `pve2` first, because its USB-C power is weak.

**Check the pause counters** on each node. Find the adapter name with `ip -br l`. Run this a few times, a day apart; numbers that keep rising are evidence.

```bash
apt install -y ethtool
ethtool -S <enx-name> | grep -i pause
```

**Optional switch:** the MacBooks plug straight into the router today. If you add a switch, plug both MacBooks into it with **one** cable from the switch to the router. A second one creates a loop.

**Stop the laptops from sleeping.** First check the current setting on each node:

```bash
systemd-analyze cat-config systemd/logind.conf | grep -i HandleLid
```

If these aren't set, add them to `/etc/systemd/logind.conf`, then run `systemctl restart systemd-logind`:

```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

Then make sure nothing can suspend the laptop at all:

```bash
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

**Turn off pause signals.** Some adapters refuse this.

```bash
ethtool -A <enx-name> autoneg off rx off tx off
```

To keep it after a reboot, add this line under `iface <enx-name> inet manual` in `/etc/network/interfaces`, then run `ifreload -a`:

```
post-up /usr/sbin/ethtool -A <enx-name> autoneg off rx off tx off || true
```

**Turn off USB power-saving.** It can make USB Ethernet adapters drop. Add `usbcore.autosuspend=-1` to the kernel options:

- If `/etc/kernel/cmdline` exists, add it to the end of that line and run `proxmox-boot-tool refresh`.
- Otherwise, add it inside `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and run `update-grub`.

Reboot, then check with `cat /sys/module/usbcore/parameters/autosuspend` (it should say `-1`).

## Outage log

| Date and time | Router light | Modem light | Modem event log | MacBooks plugged in? | Heavy upload (PS5, backups)? | `netwatch` said | What brought it back | Notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

## Weekly tally

| Week | MacBooks | Drops | Notes |
|---|---|---|---|
| 1 | Plugged in | | |
| 2 | Ethernet unplugged | | |
