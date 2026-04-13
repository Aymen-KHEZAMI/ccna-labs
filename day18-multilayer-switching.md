# Day 18 – Multilayer Switching

## 🎯 Objectifs
- Configurer un switch multicouche (L3) pour faire du routage inter-VLAN via SVI
- Activer le routage IP sur le switch
- Comparer avec la méthode Router-on-a-Stick

## 🖧 Topologie
```
PC1 (VLAN 10) ──┐
                SW1 (L3)
PC2 (VLAN 20) ──┘
```
Le switch L3 effectue le routage directement, sans routeur externe.

## ⚙️ Commandes essentielles

```bash
# Activer le routage IP sur le switch L3
SW1(config)# ip routing

# Créer les SVIs (Switch Virtual Interface)
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.1 255.255.255.0
SW1(config-if)# no shutdown

SW1(config)# interface vlan 20
SW1(config-if)# ip address 192.168.20.1 255.255.255.0
SW1(config-if)# no shutdown

# Configurer un port routed (lien vers routeur externe)
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# no switchport
SW1(config-if)# ip address 10.0.0.2 255.255.255.252

# Vérification
SW1# show ip route
SW1# show interfaces vlan 10
SW1# show ip interface brief
```

## ✅ Points clés
- `ip routing` est indispensable pour activer le routage sur un switch L3
- Les SVIs sont des interfaces virtuelles associées à chaque VLAN
- Plus performant que Router-on-a-Stick car le routage est fait en hardware (ASIC)
