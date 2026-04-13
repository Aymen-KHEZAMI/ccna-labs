# Day 25 – EIGRP Configuration

## 🎯 Objectifs
- Configurer EIGRP sur plusieurs routeurs
- Comprendre la métrique composite et l'algorithme DUAL
- Configurer les passive interfaces et la redistribution de route par défaut

## 🖧 Topologie
```
PC1 ── R1 ── R2 ── R3 ── PC2
        \         /
         ── R4 ──
```

## ⚙️ Commandes essentielles

```bash
# Activer EIGRP (AS number doit être identique sur tous les routeurs)
R1(config)# router eigrp 100
R1(config-router)# network 192.168.1.0 0.0.0.255
R1(config-router)# network 10.0.0.0 0.0.0.3
R1(config-router)# no auto-summary

# Passive interface (ne forme pas d'adjacence, annonce quand même le réseau)
R1(config-router)# passive-interface GigabitEthernet0/0

# Injecter une route par défaut
R1(config-router)# redistribute static
R1(config)# ip route 0.0.0.0 0.0.0.0 [next-hop]

# Vérification
R1# show ip eigrp neighbors
R1# show ip eigrp topology
R1# show ip route eigrp
R1# show ip protocols
```

## ✅ Points clés
- L'**AS number** EIGRP doit être identique sur tous les routeurs du même domaine
- **DUAL** (Diffusing Update Algorithm) garantit des routes sans boucle
- `no auto-summary` est essentiel pour éviter les problèmes de routes classful
- La **passive-interface** empêche l'envoi de hello EIGRP vers les hôtes finaux
