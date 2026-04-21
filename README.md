# Documentation Clinique Pasteur — Projet 3

Infrastructure haute disponibilité — BTS SIO SISR 2026
**Lycée Gustave Flaubert | Abraham Emmanuel**

## Présentation

Déploiement d'une infrastructure réseau sécurisée et haute disponibilité pour exposer une API Node.js utilisée par une application mobile de suivi médical (Mission 4 – Suivi des patients).

## Architecture réseau

| Réseau | Plage IP |
|--------|----------|
| DMZ | 10.0.11.0/24 |
| LAN | 10.0.1.0/24 |

## Machines virtuelles

| VM | Rôle | IP | OS |
|----|------|----|----|
| server-nginx | Reverse proxy / Load balancer | 10.0.11.30 | Debian 12 |
| server-nodejs-1 | Instance Node.js n°1 | 10.0.11.31 | Debian 12 |
| server-nodejs-2 | Instance Node.js n°2 | 10.0.11.32 | Debian 12 |
| server-supervision | Supervision Nagios | 10.0.11.x | Debian 12 |

## Documentation

### Infrastructure
- [Schéma réseau](projet/schema-reseau.md)

### Serveurs
- [Nginx — Reverse proxy & Load balancing](nginx-load-balancer.md)
- [Serveurs Node.js](nodejs-serveurs.md)
- [Gestion des processus PM2](pm2-gestion-processus.md)

### Sécurité
- [Sécurisation HTTPS](https-securisation.md)
- [Règles Stormshield](stormshield-regles.md)

### Accès distant
- [Ngrok](ngrok-acces-distant.md)

### Supervision & Tests
- [Supervision Nagios](supervision/nagios-supervision.md)
- [Tests de tolérance aux pannes](tests/tests-tolerance-pannes.md)
