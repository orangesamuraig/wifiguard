# wifiguard

One-file macOS tool that makes public Wi-Fi safer without slowing you down. No dependencies.

```bash
./wifiguard check        # audit: open network, captive portal, TLS interception, ARP spoofing, DNS, firewall, exposed ports
./wifiguard speed        # benchmark DNS resolvers + throughput
sudo ./wifiguard on      # firewall + stealth mode, switch to the fastest public DNS resolver
./wifiguard doh          # generate a DNS-over-HTTPS profile (encrypts DNS lookups)
./wifiguard watch        # alert if the gateway MAC changes (MITM / ARP spoofing)
sudo ./wifiguard off     # restore everything `on` changed
```

Log in to any captive portal first, then run `check`.

## Automatic mode
```bash
sudo ./wifiguard install   # background service (launchd), starts at boot
sudo ./wifiguard trust     # run while on home/office Wi-Fi so it is left alone
./wifiguard status
sudo ./wifiguard uninstall # remove the service and restore your settings
```
Every network is treated as public unless you `trust` it. On a new untrusted network the service turns on the firewall and stealth mode immediately, waits until you have passed any captive portal, then switches to the fastest public DNS (and reverts if that DNS doesn't work there). When you return to a trusted network it restores your original settings. While connected to an untrusted network it also watches for attacks. It **notifies you and turns Wi-Fi off** if the router's MAC changes while its IP stays the same (ARP spoofing), or if two independent HTTPS sites both fail certificate verification (man-in-the-middle). A router address showing up under several IPs only triggers a notification, since some networks do that legitimately. Reconnecting re-runs the checks. Networks are identified by gateway IP + MAC, because macOS hides SSIDs from scripts. Log: `/var/log/wifiguard.log`.

The service runs as root from a root-owned copy in `/usr/local/libexec`; re-run `install` after updating the script.

## What it does not do
It cannot encrypt your traffic. On a public network, use a VPN for anything sensitive; wifiguard reduces exposure and detects some attacks. `on` only changes the firewall and the Wi-Fi DNS servers, and saves the originals in `/var/db/wifiguard/state` for `off`.
