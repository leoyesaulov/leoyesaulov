# Hi, I'm Leo 👋

Informatics student at **TUM** (B.Sc., minor in maths), focused on **networking, infrastructure and SRE**.

📍 Munich · 🌐 [omniserv.me](https://omniserv.me) · 💼 [LinkedIn](https://www.linkedin.com/in/leonid-yesaulov-836b98217/) · ✉️ leo@omniserv.me

## 🧪 iLab 2: networking lab @ TUM
Chair of Network Architectures and Services (Prof. Carle), WS 2026/27
- Built a dual-stack IPv6 network: 6 hosts, 2 Cisco routers, 2 switches (SLAAC, DHCPv6, DNS64/NAT64)
- Reproduced the 2008 YouTube BGP hijack to analyse route propagation
- SDN: IPv4 forwarding and firewall rules on P4 switches (**bmv2**, **T4P4S**), load-tested with **MoonGen**
- nginx reverse proxy with TLS termination; attack analysis from auditd and Suricata logs
- WebAuthn, mutual TLS and OpenID Connect

## 🏠 [Omniserv](https://github.com/omniserv-me/omniserv): my self-hosted service platform
- 4 containerised services on a Raspberry Pi 5, exposed via **Cloudflare Tunnel** with no open router ports; remote admin through Cloudflare Zero Trust
- API gateway that authenticates public REST requests and routes them to internal services over **gRPC**
- CI/CD on a **self-hosted GitHub Actions runner** that rebuilds the service images on every push to main
- Services include a MongoDB-backed spending tracker, presence-based home automation and my [portfolio site](https://omniserv.me)

## 🏆 Hackathons
- **msg Code & Create**: 1st place · Jul 2026 · deployed on AWS EC2
- **EHL Hackathon** (QuantCo track) · Aug 2026 · Google Cloud Run
- **LegalLovesTech** · 2026 · Google Cloud Run

## 🧰 Toolbox
**Networking:** IPv6 · BGP · DNS · TLS · Cisco · P4 (bmv2, T4P4S) · MoonGen  
**Infrastructure:** Linux (Arch, Debian) · Docker Compose · nginx · Traefik · Caddy · Cloudflare · GitHub Actions · AWS EC2 · Google Cloud Run  
**Code:** Python · gRPC · MongoDB · Java · C/C++ · Go

Also volunteered as an organiser for Google DevFest Munich 2026 with GDG Cloud Munich.
