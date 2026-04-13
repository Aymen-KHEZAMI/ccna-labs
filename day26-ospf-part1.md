# Day 26 – OSPF Part 1

## 🎯 Objectifs
- Configurer OSPF single-area (area 0)
- Comprendre l'élection DR/BDR sur les réseaux multi-accès
- Vérifier les adjacences et la table de routage OSPF

## 🖧 Topologie
```
PC1 ── R1 ── R2 ── R3 ── PC2
```

## ⚙️ Commandes essentielles

```bash
# Activer OSPF
R1(config)# router ospf 1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# network 10.0.0.0 0.0.0.3 area 0

# Configurer le Router-ID manuellement (recommandé)
R1(config-router)# router-id 1.1.1.1

# Passive interface (pas d'envoi de hello)
R1(config-router)# passive-interface GigabitEthernet0/0

# Vérification
R1# show ip ospf neighbor
R1# show ip ospf database
R1# show ip route ospf
R1# show ip ospf interface brief
```

## 📊 États d'adjacence OSPF

| État | Description |
|------|-------------|
| Down | Pas de hello reçu |
| Init | Hello reçu, pas encore bidirectionnel |
| 2-Way | Bidirectionnel → élection DR/BDR |
| ExStart | Négociation master/slave |
| Exchange | Échange des DBD |
| Loading | Demande des LSA manquants |
| Full | Adjacence complète |

## ✅ Points clés
- OSPF utilise le **Router-ID** pour identifier chaque routeur (IP loopback ou configurée manuellement)
- Sur les réseaux broadcast (Ethernet), un **DR** et **BDR** sont élus pour optimiser les échanges LSA
- Priorité DR par défaut : **1** — augmenter pour forcer l'élection
