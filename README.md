# RDNS-PHUN
Set up of Raspberry Pi5 with PiHole and Unbound as a self hosted recursive DNS server
# Pi-hole + Unbound on a Raspberry Pi 5

> **Status:** Completed
**Date:** 18.11.2026
**Skills:** Linux · SSH · DNS · DHCP · DNSSEC · Troubleshooting · Hardening
> 

---

## 1. Summary

In this project of my home-lab I’ve built one of the most classic, but I think very useful for a beginner like me, Cyber Security / OPSEC setups. Using a Raspberry Pi5 with Pi-hole as a DNS server to block different kinds of trackers, ads and malicious sites. Setting up after Unbound as a recursive DNS server, to make the one of my ISP obsolete for a better privacy.

---

## 2. Goals

- Network-level ad and tracker blocking
- Recursive DNS without depending on my ISP’s resolver for better privacy
- DNSSEC validation
- Learn headless Linux server administration
- Practice with SSH key on a real situation
- Improve debugging
- Trying to learn what is the job of a SOC Junior Analyst
- A better understanding of how a DNS query actually works

---

## 3. Architecture

As a reverence diagram I like the one of HTB academy, that also explain the concept and workflow of DNS query very well.

<img width="830" height="385" alt="image" src="https://github.com/user-attachments/assets/ac6a20fb-7501-4224-be98-df2c3a7f441e" />

After this lab the diagram would look more something like this.

<img width="2443" height="795" alt="DNS-Recursive-Iterative-Lookup-Diagram-216206085" src="https://github.com/user-attachments/assets/463e1146-12a2-40f3-8ac5-e0d4422e1bec" />

Where the recursive DNS Server is Pi-Hole + Unbound.

---

## 4. Hardware & Software

| Component | Details |
| --- | --- |
| Hardware | Raspberry Pi 5, 4 GB RAM, 128 GB microSD |
| OS | Raspberry Pi OS Lite (64-bit) |
| Connection | Ethernet to router |
| DNS filter | Pi-hole (version: 6.0 ) |
| Recursive resolver | Unbound (version: ) |
| Blocklists | StevenBlack, Hagezi Pro, Hagezi TIF |
| Admin machine | Linux Omarchy PC |

---

## 5. Setup Steps

### 5.1 Installing RPI-Manager

So as a first step I have to set up the Raspberry Pi to be used only through SSH. To do that I have to take the SD card and flash it with the Raspberri Pi Imager

As I work on Linux Omarchy I had to install it trough the Arch repository :

```bash
sudo pacman -S rpi-manager
```

Once installed I already had the first problem, if I tried to open it from the Omarchy launcher, after asking me the sudo password, it was crashing.

The problem was coming, from the fact that rpi-manager is running on the old X11 display protocol and Omarchy is using Wayland.

<img width="997" height="363" alt="screenshot-2026-11-18_17-24-28-ghostty" src="https://github.com/user-attachments/assets/0100344c-9092-4771-9fdb-24e354ebe915" />

I debugged using Claude. Then afterwards I’ve returned on it and looked back at the problem. This is not inherent to the Pi-hole / Unbound project. You can skip to 5.2 if you want.

I also want to say that this part doesn’t come from my deep understanding of how Linux works, I’m trying to understand what happened as writing.

Looking at the output when trying to run the rpi-imager from the terminal we can understand what happens.

```bash
Running as root via sudo
Original user: nick / Original UID: 1000
```

The rpi-imager restart as root via sudo, as to write raw bytes to a disk it needs root permissions, keeping my session (nick). It keeps my session because the graphical session can be used only from the actual user, root is another user so it would be seen as a stranger in this situation.

```bash
DISPLAY already set to: :0
XAUTHORITY already set to: /home/nick/.Xauthority
```

Those are X11 variables. DISPLAY tells to open the graphical session on X11 display 0. In Omarchy there is a compatibility plug in for it, so in this situation XWayland on display 0

XAUTHORITY tells where to find the cookies permissions to do that, but as you will see there is no such a directory on an Omarchy system, as that is the original directory for the old X11 display server protocol.

```bash
Set XDG_RUNTIME_DIR to: /run/user/1000
Set DBUS_SESSION_BUS_ADDRESS to: ...
```

Those two lines as explained before try to keep the root process to my desktop session, but on the next one :

```bash
Authorization required, but no authorization protocol specified
```

That is the error message that doesn’t find the authorization on /home/nick/.Xauthority - This path doesn’t exist and doesn’t hold the cookies for my XWayland session

You have to know, if you don’t, like me until now, that programmers uses GUI toolkits. Those are frameworks to build graphical apps for Linux. In this case is Qt (Cute), the other main one used is GTK.

```bash
qt.qpa.xcb: could not connect to display :0
qt.qpa.plugin: From 6.5.0, xcb-cursor0 or libxcb-cursor0 is needed to load the Qt xcb platform plugin.
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
```

Here Qt tells us that it doesn’t have the permission to connect to the display. Then try to load a plug in that I didn’t had, looking for it in the default plug in location “”. So basically, the app wasn’t starting for two indipendet problems.

#### FIX

To solve it I needed to say to Qt to use Wayland instead of X11. We can either run a command every time. Or create a script…

With the help of Claude I’ve created a script. 

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/rpi-imager-wayland <<'EOF'
#!/usr/bin/env bash
exec pkexec env QT_QPA_PLATFORM=wayland WAYLAND_DISPLAY="$WAYLAND_DISPLAY" XDG_RUNTIME_DIR="$XDG_RUNTIME_DIR" /usr/bin/rpi-imager "$@"
EOF
chmod +x ~/.local/bin/rpi-imager-wayland
```

Copied the original system launcher to my user launcher folder

```bash
mkdir -p ~/.local/share/applications
cp /usr/share/applications/com.raspberrypi.rpi-imager.desktop ~/.local/share/applications/
```

Then changed which command the copied launcher runs

```bash
sed -i "s|^Exec=.*|Exec=$HOME/.local/bin/rpi-imager-wayland|" ~/.local/share/applications/com.raspberrypi.rpi-imager.desktop
```

So now every time I open the rpi-imager, it will use wayland

### 5.2 Headless OS installation

To install the Headless Raspberry Pi 5 Lite OS you have to flash the SD card that comes with it using the rpi-manager.

Select the OS → Raspberry Pi OS Lite (64-bit) under Raspberry Pi OS other

!screenshot-2026-11-19_20-19-50-rpi-imager.png

!screenshot-2026-11-19_20-20-16-rpi-imager.png

Be sure to flash it on the sd card and not flash one of your SSD. That would be sad 😉

Setup Hostname, User, Password, and the rest

IMPORTANT - Enable SSH public key authentication only. If I don’t have one I create it with :

```bash
ssh-keygen -t ed25519
```

Find it under *~/.ssh/id_ed25519.pub* then copy the content it in to the rpi-manager. Be sure to copy the whole key including the first part that tells what kind of key it is in my case was ssh-ed25512 KEY. You also have to set a password for the ssh key, don’t confuse it with the user one.

<img width="876" height="251" alt="screenshot-2026-11-19_20-22-13-rpi-imager" src="https://github.com/user-attachments/assets/1d803fb4-9f3c-4b6b-be0d-7c2201492554" />

Turn off Raspberry Pi Connect

Do not use Wi-Fi, as the password will be stored automatically on the device for auto-reconnecting to it.

### 5.3 Network configuration

As connecting via SSH will be the only way I use my Pi I have to set it on a fix IP

There is 2 way to do that:

1. Set up the static IP directly on the device
2. Set up a DHCP reservation from our router web interface

I personally used the DHCP reservation, as 192.168.1.100

<img width="1563" height="709" alt="screenshot-2026-11-19_21-10-13-brave-browser" src="https://github.com/user-attachments/assets/9ee78847-cb81-4006-bfe9-5bf81dd43bcc" />

To find the IP and MAC address of the Pi hole I can also run an nmap command

```bash
sudo nmap -sn 192.168.1.0/24
```

<img width="478" height="148" alt="image 1" src="https://github.com/user-attachments/assets/a81ca099-a3e5-432a-9075-62015365c03b" />

### 5.4 Pi-hole installation and basic config

To install pi hole once logged in to the Pi via SSH I used the curl command to download it

```bash
curl -sSL https://install.pi-hole.net
```

I’ve then had a quick look in to it to be sure I’ve installed something safe before running it

```bash
grep -o 'https://[^ "]*' pihole-install.sh | sort -u
```

<img width="865" height="490" alt="image 2" src="https://github.com/user-attachments/assets/050a8b9b-27bb-49c1-bf8e-4896834ecf12" />

It is just a safe habit I’ve learned while studying the basics of Bash

Once installed I wanted to add some additional blocking lists other than the included one with the installation from Steve Black

Looking around on forums the most advised where a combo of 2 block lists from Hagezi

1. **Multi-PRO**  - “Cleans up the internet and protects your privacy. Blocks ads, trackers, metrics, telemetry, phishing, malware, scams, fakes, cryptojacking, and other junk.”
2. **Threat Intelligence Feeds** - “This block list targets malware, cryptojacking, scams, spam, and phishing. It blocks domains known for spreading malware, running phishing attacks, and hosting command-and-control servers.”

For Pi-hole the type of list that I needed is the Adblock 

<img width="560" height="129" alt="screenshot-2026-11-18_23-17-20-brave-browser" src="https://github.com/user-attachments/assets/f51b6632-20cf-4e90-94b1-f868c5ef7543" />

I was curious about the difference, it’s just a difference of syntax that depend on the DNS software that is used.

Here you can see a screenshot of my dashboard after 24 Hours of using Pi-Hole as a DNS :

<img width="1269" height="709" alt="image 3" src="https://github.com/user-attachments/assets/2211d2fb-7433-4c7e-8904-7796b6c94aa9" />

<img width="1007" height="838" alt="image 4" src="https://github.com/user-attachments/assets/323534e6-2693-46c4-90a4-ccf783141963" />

### 5.5 Client configuration

After the installation of p-hole I will also have to change the DNS server of the Network from the router web application, if I want that all the devices on the network go trough it. So to make Pi-Hole working at the private network level. 

As this is not possible with my ISP’s sloppy router, I will set up the DNS directly on my Omarchy-PC

<img width="1226" height="463" alt="image 5" src="https://github.com/user-attachments/assets/317f946d-455e-45c1-bb46-8d26a43521d9" />

Now all the DNS queries of my machine will go trough the Pi-Hole, but my ISP will still do the job of the recursive server. And I don’t want that, as the objective is to have more privacy when surfing the web.

### 5.6 Unbound configuration

So let’s install Unbound :

```bash
sudo apt install unbound
```

I can then set up the configuration file that is located in 

`/etc/unbound/unbound.conf.d/pi-hole.conf`

```bash
nick@Pi5-nick:~ $ cat /etc/unbound/unbound.conf.d/pi-hole.conf
server:
    # --- Logging ---
    verbosity: 1              # 0 = only errors. # 1 = operational functions. Raise when debugging.

    # --- Who can reach it ---
    interface: 127.0.0.1      # listen only on the Pi itself (localhost)
    port: 5335                # not 53: Pi-hole already uses 53

    # --- Protocols ---
    do-ip4: yes
    do-udp: yes               # DNS normally uses UDP
    do-tcp: yes               # TCP for large answers
    do-ip6: no                # set yes only if your network has working IPv6
    prefer-ip6: no

    # --- Security hardening ---
    harden-glue: yes              # reject extra answers outside the asked domain (anti-poisoning)
    harden-dnssec-stripped: yes   # if a signed domain arrives unsigned, treat it as an attack
    use-caps-for-id: no           # an anti-spoofing trick; off because it breaks some servers

    # --- Performance ---
    edns-buffer-size: 1232    # max UDP answer size, avoids fragmented packets
    prefetch: yes             # refresh popular entries before their TTL expires
    num-threads: 1            # one thread is plenty for a home network
    so-rcvbuf: 1m             # receive buffer size

    # --- Privacy for your LAN ---
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
    private-address: fd00::/8
    private-address: fe80::/10
```

#### **Logging**

Those settings tell to pi-hole which logs have to be recorded, with 0 I will record only the errors, with 1 I will record the operational information, such as startup shutdown and updates. Those are the different levels of verbosity:

- Level 0 means no verbosity, only errors
- Level 1 gives operational information
- Level 2 gives detailed operational information
- Level 3 gives query level information
- Level 4 gives algorithm level information
- Level 5 logs client identification for cache misses

Source : https://docs.pi-hole.net/guides/dns/unbound/

Increasing the verbosity can be useful for debugging. But not on normal use keep 0 or 1.

#### Who can reach it

This is telling to unbound where it should listen, we want to listen only on local host, the Pi itself.

#### Protocols

Wich protocols unbound should use, IPv4, UDP as DNS use it normally, TCP for large DNS answers, my network has no working IPv6.

#### Security Hardening

**harden-glue:** accept extra records (glue) only if they're within the zone that the answering server is authoritative for (in-bailiwick). Discard everything else. So for example if it’s trying to resolve google.com, it will not accept gooogle.com (with 3 o’s), that could be a DNS cache poisoning. But it will accept something like accounts.google.com

**harden-dnssec-stripped:** It requires a DNSSEC data from the trust anchored zones. If the parent's DS record says a zone is signed, an unsigned answer from it is treated as an attack (SERVFAIL), which blocks signature-stripping downgrade attacks. Essentially if Unbound know’s that is doing a query of a signed domain, it will not accept a reply without a signature.

**use-caps-for-id:** This option, randomises the upper/lower case of the query name (gOoGLe.CoM) and expects the answer to echo the exact same case. A *blind* spoofer can't know the pattern. So it’s an addiction to the security setup. It is turned off because some authoritative servers don’t preserve capitals letters. It’s a trade-off, a bit less security for a better stability

#### Performance

**edns-buffer-size:** DNSSEC data packets are larger then the traditional 512 bytes DNS packets. EDNS is the Extentsion mechanism for DNS. This allows us to send over UDP larger data packet. This setting set the maximum UDP answer size. If the packet is larger DNSSEC will use a TCP as a fallback mechanism. This avoid fragmented packets.

**prefetch:** DNS-Prefetch is the attempt to resolve a domain name before the client request any resource from it. Once Unbound has resolved a DNS domain it will store it in a cache. This setting if enable refreshes popular cache entries in the background shortly before their TTL expires, only for the frequent domains. For example the search engine you normally use.

**num-threads:** A single thread is more than enough for a home network. If you are setting up Unbound for another application where you have a big volume of DNS querys you mybe want to increase the number of threads used.

**so-rcvbuf:** Is the size of the buffer the kernel allocates to hold the data arriving into the given socket, during the time between it arrives over the network, and when it is read by the program that owns this socket. Larger kernel receive buffer ensure it is large enough to not lose messages in traffic spikes. If data arrives and you aren't reading it, the buffer will fill up. With TCP the sender will be told to slow down. With UDP the new packets will just be discarted.

#### Privacy

This part tells Unbound that all the listed addresses are private IPs. So it doesn’t have to accept anything from them. It is a built in default configuration.

---

## 6. Security Decisions

| Decision | Reason |
| --- | --- |
| SSH: public key only, password login disabled | Removes the risk of password guessing and brute-force attacks. Without the private key, login is impossible. |
| Personal username instead of default | Default usernames (like “pi”) are the first ones attackers try. A non-default name means an attacker must guess the username as well as the credential. |
| Pi Connect disabled | Avoids trusting a third-party cloud service. A compromised account would give a shell on a device inside my network. That in this case is used as DNS server. |
| Wi-Fi disabled (Ethernet only) | No need to enable Wi-Fi as I’ve connected the Raspberri Pi with an ethernet cable to the router. In addition if I would connect it to Wi-Fi the password will be stored on the device. |
| Installer script reviewed before running | The installer runs as root. Instead of running it directly, I downloaded it, read it and checked which domains it fetches from: official Pi-hole and GitHub sources. Just a good everyday habit. |
| Unbound listens only on 127.0.0.1 | That is the localhost address, as it is on the Pi, all my DNS traffic will come from there as I’m using Pi-Hole as DNS server. |
| DNSSEC hardening options enabled | harden-glue to avoid DNS chache poisoning. 
harden-dns-sec stripped to avoid signature-stripping downgrade attacks. |
| Privacy level chosen: 0 | Only my own devices use the Pi-hole, and full query logs are needed to analyse DNS traffic. If other household members use it, the level should be reconsidered, because level 0 exposes every site they visit to the admin. |

---

## 7. Troubleshooting

### 7.1 Rpi-manager not booting properly

- **Problem:** Not able to open rpi-manager from the launcher
- **Cause:** Display protocol bad configuration
- **Fix:** Script that say to Qt to use Wayland and not X11
- **Lesson:** Understood what a display protocol is and what a GUI toolkit is

### 7.2 SSH misconfiguration

- **Problem:** I wasn’t able to connect on the Raspberry Pi by SSH at the first attempt.
- **Cause:** I didn’t copied the full key, I’ve left out the first par that is telling what type of key it is, in my case ssh-ed25512 ….
- **Fix:** Reflashing the sd card of the Raspberry Pi copying the key in the correct way
- **Lesson:** How to use private and public keys for SSH

---

## 8. Verification & Testing

| Test | Command | Expected | Result |
| --- | --- | --- | --- |
| Normal resolution | `dig sbb.ch @<pi-ip>` | Real IP | ✅ |
| Ad domain blocked | `dig doubleclick.net @<pi-ip>` | `0.0.0.0` | ✅ |
| Upstream is Unbound | `grep forwarded /var/log/pihole/pihole.log` | `127.0.0.1#5335` | ✅ |
| DNSSEC: bad signature | `dig fail01.dnssec.works @<pi-ip>` | `SERVFAIL` | ✅ |
| DNSSEC: good signature | `dig dnssec.works @<pi-ip>` | `NOERROR` + `ad` flag | ✅ |
| Unbound not exposed | `dig pi-hole.net @<pi-ip> -p 5335` | Timeout | ✅ |

---

## 9. Limitations & Known Risks

- Caps ID OFF
- Single point of failure
- Crappy router

---

## 10. Lessons Learned

1. Display Protocol
2. Gui toolkit
3. DNSSEC basics
4. SSH public/private key usage
5. Blocklists
6. DHCP Reservations
7. Flashing SD card for Raspberry Pi
8. Functioning of a Recursive DNS server

---

## 11. References

- https://docs.pi-hole.net/
- https://docs.pi-hole.net/guides/dns/unbound/
- https://github.com/hagezi/dns-blocklists
- https://www.raspberrypi.com/documentation/
- https://dnsinstitute.com/documentation/dnssec-guide/
- https://kb.isc.org/docs/aa-01122
- https://kb.isc.org/docs/aa-01316
- https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound.conf.html
- https://stackoverflow.com/questions/4257410/what-are-so-sndbuf-and-so-rcvbuf
