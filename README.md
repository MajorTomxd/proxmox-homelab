# Home Lab & Monitoring

## Project Overview
This repository documents the architecture, deployment, and ongoing construction of a self-hosted home lab environment built on top of a Type-1 Hypervisor. I built this home lab as a personal playground to learn how enterprise networks actually operate. It gives me a safe space to get hands-on experience with Type-1 virtualization, deploy apps inside containers, and track live network uptime.

---

## What I Used & How It Connects

* **The Foundation (Proxmox VE):** A bare-metal hypervisor that hosts everything and lets me split my physical mini PC into isolated virtual environments.
* **The Engine (Docker):** Running inside a dedicated Debian Linux Container (LXC). This handles all my applications smoothly without cluttering the main Proxmox system.
* **The Command Center (Heimdall):** My central web dashboard, organized to give me quick, one-click access to all my local services.
* **The Watchdog (Uptime Kuma):** A continuous monitoring tool that pings my network devices and alerts me instantly if a service drops or lags.

---

## Troubleshooting

Building this wasn't entirely smooth sailing, and I ran into a few roadblocks that actually taught me the most:

* **Incident 1:** I accidentally locked myself out of my Heimdall dashboard. I tried hunting for the database file to force a reset, but learned the hard way that Docker keeps its application files strictly isolated. It was a great lesson in how Docker volumes actually map data behind the scenes, which eventually helped me track down the files and wipe the slate clean.

* **Incident 2:** When the dashboard configuration got completely messed up, I stopped wasting time trying to patch broken files. Instead, I embraced a standard industry habit: delete the broken container entirely and use a fresh command to spin up a clean one in seconds.

---

## Lab Update Log

Using this section to document updates, configuration changes, or newly deployed services.

Project has been temporarily paused for other projects.

As of 30th of July the server has been completely reused as a decated minecraft server.
Using a PF sense virtualised router I am able to portforward allowing users from anywhere to connect. Server is hosted on a light weight Debian Linux server with small plugins keeping the server fast and easy running. 

Also hosting a Discord bot off the server to provide users with key information on server updates and key information like server status, players and latency. 


---

