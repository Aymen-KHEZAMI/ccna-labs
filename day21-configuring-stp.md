# Day 21 – Configuring Spanning Tree

## 🎯 Objectifs
- Forcer l'élection d'un Root Bridge spécifique
- Configurer les priorités STP par VLAN
- Utiliser PortFast et BPDU Guard sur les ports d'accès

## 🖧 Topologie
```
        SW1 (Root Bridge forcé)
       /    \
     SW2 ── SW3
      |
    PC1
```

## ⚙️ Commandes essentielles

```bash
# Forcer SW1 comme Root Bridge (priorité basse)
SW1(config)# spanning-tree vlan 1 priority 4096
# Ou avec la commande macro
SW1(config)# spanning-tree vlan 1 root primary
SW1(config)# spanning-tree vlan 1 root secondary  # pour le backup

# Vérifier l'élection
SW1# show spanning-tree vlan 1

# PortFast sur les ports d'accès (skip listening/learning)
SW2(config)# interface FastEthernet0/1
SW2(config-if)# spanning-tree portfast

# BPDU Guard (désactive le port si un BPDU est reçu)
SW2(config-if)# spanning-tree bpduguard enable

# Activer PortFast + BPDU Guard globalement
SW2(config)# spanning-tree portfast default
SW2(config)# spanning-tree portfast bpduguard default
```

## ✅ Points clés
- La priorité STP doit être un multiple de **4096** (0, 4096, 8192...)
- **PortFast** fait passer un port directement en Forwarding — uniquement sur les ports hôtes
- **BPDU Guard** protège contre la connexion accidentelle d'un switch sur un port PortFast
