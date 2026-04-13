# Day 16 – VLANs Part 1

## 🎯 Objectifs
- Créer des VLANs sur un switch Cisco
- Assigner des ports en mode access à un VLAN
- Vérifier l'isolation du trafic entre VLANs

## 🖧 Topologie
```
PC1 (VLAN 10) ──┐
                SW1
PC2 (VLAN 20) ──┘
```
PC1 et PC2 ne peuvent pas communiquer (VLANs différents, pas de routage).

## ⚙️ Commandes essentielles

```bash
# Créer un VLAN
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config)# vlan 20
SW1(config-vlan)# name IT

# Assigner un port en mode access
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10

SW1(config)# interface FastEthernet0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20

# Vérification
SW1# show vlan brief
SW1# show interfaces FastEthernet0/1 switchport
```

## ✅ Points clés
- Un port en mode **access** n'appartient qu'à un seul VLAN
- Les VLANs isolent le trafic broadcast au niveau L2
- Sans routeur ou switch L3, deux VLANs ne peuvent pas communiquer
