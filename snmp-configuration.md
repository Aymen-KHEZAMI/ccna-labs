# SNMP Configuration

## 🎯 Objectifs
- Configurer SNMP v2c et v3 sur des équipements Cisco
- Définir les community strings en lecture seule et lecture/écriture
- Configurer les traps SNMP vers un serveur de supervision

## 🖧 Topologie
```
R1, R2, SW1 ──── Réseau ──── Serveur NMS (192.168.1.100)
(agents SNMP)               (ex: SolarWinds, PRTG, Zabbix)
```

## ⚙️ Commandes essentielles

```bash
# --- SNMP v2c (simple, non chiffré) ---

# Configurer une community en lecture seule (RO)
R1(config)# snmp-server community PUBLIC ro

# Community en lecture/écriture (RW) — à éviter en production
R1(config)# snmp-server community PRIVATE rw

# Restreindre l'accès SNMP à une ACL
R1(config)# access-list 10 permit 192.168.1.100
R1(config)# snmp-server community PUBLIC ro 10

# Configurer les traps (alertes envoyées au NMS)
R1(config)# snmp-server host 192.168.1.100 version 2c PUBLIC
R1(config)# snmp-server enable traps

# Traps spécifiques
R1(config)# snmp-server enable traps snmp linkdown linkup
R1(config)# snmp-server enable traps config
R1(config)# snmp-server enable traps ospf

# Informations de localisation et contact
R1(config)# snmp-server location "Datacenter Paris - Baie 3"
R1(config)# snmp-server contact "noc@entreprise.com"

# --- SNMP v3 (recommandé en production : authentification + chiffrement) ---
R1(config)# snmp-server group MONITORING v3 priv
R1(config)# snmp-server user ADMIN MONITORING v3 auth sha MonMotDePasse priv aes 128 MaCle

# Vérification
R1# show snmp
R1# show snmp community
R1# show snmp user
R1# show snmp group
```

## 📊 Versions SNMP

| Version | Sécurité | Usage recommandé |
|---------|----------|-----------------|
| v1 | Aucune (community en clair) | ❌ Obsolète |
| v2c | Community string (clair) | ⚠️ Réseaux isolés uniquement |
| v3 | Authentification + chiffrement | ✅ Production |

## 📊 Opérations SNMP

| Opération | Direction | Description |
|-----------|-----------|-------------|
| GET | NMS → Agent | Lire une valeur MIB |
| GET-NEXT | NMS → Agent | Lire la valeur suivante |
| SET | NMS → Agent | Modifier une valeur |
| TRAP | Agent → NMS | Alerte non sollicitée (UDP 162) |
| INFORM | Agent → NMS | Trap avec accusé de réception |

## ✅ Points clés
- **SNMPv3** est le seul à offrir authentification (SHA/MD5) et chiffrement (AES/DES)
- Les **traps** permettent une supervision proactive (panne d'interface, changement de config)
- Toujours restreindre l'accès SNMP via ACL pour éviter la collecte d'infos par des tiers
- SNMP est essentiel dans les NOC pour superviser les équipements réseau en temps réel
