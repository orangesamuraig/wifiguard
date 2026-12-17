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

## What it does not do
It cannot encrypt your traffic. On a public network, use a VPN for anything sensitive; wifiguard reduces exposure and detects some attacks. `on` only changes the firewall and the Wi-Fi DNS servers, and saves the originals in `~/.wifiguard/state` for `off`.
