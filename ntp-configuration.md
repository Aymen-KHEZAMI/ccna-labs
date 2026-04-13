# NTP Configuration

## 🎯 Objectifs
- Configurer un serveur NTP et des clients NTP sur des équipements Cisco
- Synchroniser l'horloge des routeurs et switches
- Vérifier la synchronisation et comprendre les strates NTP

## 🖧 Topologie
```
[Serveur NTP externe]
        |
       R1 (NTP Server interne)
      / | \
    R2  R3  SW1 (NTP Clients)
```

## ⚙️ Commandes essentielles

```bash
# --- Sur R1 : synchronisation vers un serveur NTP externe ---
R1(config)# ntp server 216.239.35.0           # Serveur NTP public (Google)
R1(config)# ntp server 216.239.35.4 prefer    # Serveur préféré

# R1 devient serveur NTP pour le réseau interne
R1(config)# ntp master 3                      # Strate 3

# Configurer le fuseau horaire
R1(config)# clock timezone CET 1
R1(config)# clock summer-time CEST recurring  # heure d'été automatique

# --- Sur R2, R3, SW1 : configuration en tant que clients ---
R2(config)# ntp server 192.168.1.1            # Pointer vers R1

# Authentification NTP (sécurité)
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 NTPSecret
R1(config)# ntp trusted-key 1

R2(config)# ntp authenticate
R2(config)# ntp authentication-key 1 md5 NTPSecret
R2(config)# ntp trusted-key 1
R2(config)# ntp server 192.168.1.1 key 1

# Vérification
R1# show ntp status
R1# show ntp associations
R2# show clock detail
R2# show ntp associations detail
```

## 📊 Strates NTP (Stratum)

| Strate | Description |
|--------|-------------|
| 0 | Horloge atomique / GPS (référence) |
| 1 | Serveurs directement connectés à la strate 0 |
| 2 | Synchronisés sur un serveur strate 1 |
| 3 | Synchronisés sur un serveur strate 2 |
| 15 | Limite maximale utilisable |
| 16 | Non synchronisé |

## ✅ Points clés
- `ntp master` configure le routeur comme source NTP de référence locale (utile si pas d'accès Internet)
- La synchronisation horaire est critique pour les **logs**, **certificats SSL**, **Kerberos** et la corrélation d'événements
- L'authentification NTP empêche un équipement malveillant de se faire passer pour un serveur NTP
- `show ntp status` indique si l'horloge est synchronisée et la strate courante
