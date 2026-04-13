# Day 27 – OSPF Part 2

## 🎯 Objectifs
- Modifier le coût OSPF pour influencer le choix des routes
- Configurer la redistribution de la route par défaut
- Optimiser OSPF avec les passive interfaces

## 🖧 Topologie
```
PC1 ── R1 ══════ R2 ── PC2
        \       /
         ── R3─
```
Deux chemins vers la même destination — OSPF choisit selon le coût.

## ⚙️ Commandes essentielles

```bash
# Modifier le coût OSPF sur une interface
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip ospf cost 100

# Modifier la bande passante de référence (affecte le calcul du coût)
R1(config)# router ospf 1
R1(config-router)# auto-cost reference-bandwidth 1000  # en Mbps

# Redistribuer la route par défaut vers tous les routeurs OSPF
R1(config)# ip route 0.0.0.0 0.0.0.0 [ISP next-hop]
R1(config)# router ospf 1
R1(config-router)# default-information originate

# Vérification du coût
R1# show ip ospf interface GigabitEthernet0/1
R1# show ip route ospf
R1# show ip ospf database
```

## 📐 Formule du coût OSPF
```
Coût = Bande passante de référence / Bande passante de l'interface
Coût = 100 Mbps / 1 Gbps = 1  (trop faible pour distinguer FastEthernet et GigabitEthernet)
```
→ Recommandé : passer la référence à **1000 Mbps** ou **10000 Mbps**

## ✅ Points clés
- Un coût **plus bas** = chemin préféré par OSPF
- `default-information originate` propage la route par défaut dans le domaine OSPF
- Adapter `auto-cost reference-bandwidth` à la vitesse maximale du réseau
