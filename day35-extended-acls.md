# Day 35 – Extended ACLs

## 🎯 Objectifs
- Créer des ACLs étendues pour filtrer sur IP source, IP destination, protocole et port
- Placer les ACLs correctement (au plus près de la source)
- Tester des scénarios de filtrage précis (HTTP autorisé, Telnet bloqué)

## 🖧 Topologie
```
PC1 (192.168.1.10) ──┐
                      R1 ── R2 ── Serveur Web (192.168.3.1)
PC2 (192.168.2.10) ──┘
```
Objectif : autoriser HTTP depuis PC1, bloquer Telnet depuis PC2.

## ⚙️ Commandes essentielles

```bash
# ACL étendue nommée
R1(config)# ip access-list extended TRAFFIC_POLICY

# Autoriser HTTP (port 80) depuis PC1 vers le serveur
R1(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 host 192.168.3.1 eq 80

# Autoriser HTTPS (port 443)
R1(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 host 192.168.3.1 eq 443

# Bloquer Telnet (port 23) depuis PC2
R1(config-ext-nacl)# deny tcp 192.168.2.0 0.0.0.255 any eq 23

# Autoriser tout le reste
R1(config-ext-nacl)# permit ip any any

# Appliquer au plus près de la source (interface d'entrée)
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip access-group TRAFFIC_POLICY in

# Vérification
R1# show access-lists
R1# show access-lists TRAFFIC_POLICY
R1# show ip interface GigabitEthernet0/0
```

## 📊 Protocoles et ports courants

| Service | Protocole | Port |
|---------|-----------|------|
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| Telnet | TCP | 23 |
| SSH | TCP | 22 |
| DNS | UDP/TCP | 53 |
| DHCP | UDP | 67/68 |
| ICMP (ping) | ICMP | — |

## 📌 Règle de placement

> **ACL étendue → placer au plus près de la source**  
> (pour bloquer le trafic le plus tôt possible et ne pas charger le réseau inutilement)

## ✅ Points clés
- Les ACLs étendues filtrent sur : IP source, IP destination, protocole, port source, port destination
- Mot-clé `host` = masque générique `0.0.0.0` (une seule IP)
- Mot-clé `any` = masque générique `255.255.255.255` (toutes les IPs)
- `eq` = égal au port, `gt` = supérieur, `lt` = inférieur, `range` = plage de ports
