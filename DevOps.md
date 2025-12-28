Linux Services, Ports, Logs & Firewall
1️⃣ Core Concepts

A service is a background program providing functionality

A port is a logical number where a service receives traffic

A port does nothing without a process

LISTEN means:

The service is running and waiting to accept incoming connections on a specific port

2️⃣ TCP vs UDP (DevOps level)

TCP → reliable (HTTP, HTTPS, SSH)

UDP → fast, unreliable (DNS, streaming)

📌 HTTPS (443) → TCP

3️⃣ Inspect Listening Services
ss -tln        # TCP listening ports
sudo ss -tlnp  # TCP listening ports + process


PID = process ID

FD = resource used by the process

Same PID + different FD = same service, multiple sockets

4️⃣ Service Management (systemctl)
sudo systemctl status <service>
sudo systemctl start <service>
sudo systemctl stop <service>
sudo systemctl restart <service>
sudo systemctl enable <service>

⚠️ CRITICAL RULE

start = now

enable = at boot

Best practice:

sudo systemctl enable --now <service>

5️⃣ Logs (journalctl)
sudo journalctl -u <service>
sudo journalctl -u <service> -n 20
sudo journalctl -u <service> -f


📌 If a service fails, the reason is in the logs.

6️⃣ Firewall (Ubuntu – ufw)
sudo ufw status
sudo ufw allow ssh
sudo ufw enable

⚠️ GOLDEN RULE

Allow SSH BEFORE enabling firewall, or you lock yourself out.

🧠 DevOps Troubleshooting Flow

Is the service listening? (ss)

Is it running? (systemctl)

What do logs say? (journalctl)

Is firewall blocking it? (ufw)
