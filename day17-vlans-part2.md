# Day 17 – VLANs Part 2

## 🎯 Objectifs
- Configurer un lien trunk entre switch et routeur (Router-on-a-Stick)
- Mettre en place l'inter-VLAN routing via sous-interfaces
- Vérifier la communication entre VLANs via le routeur

## 🖧 Topologie
```
PC1 (VLAN 10) ──┐
                SW1 ══ (trunk) ══ R1
PC2 (VLAN 20) ──┘
```

## ⚙️ Commandes essentielles

```bash
# Configurer le port trunk sur le switch
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20

# Configurer les sous-interfaces sur le routeur (Router-on-a-Stick)
R1(config)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0

R1(config)# interface GigabitEthernet0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0

# Vérification
SW1# show interfaces trunk
R1# show ip interface brief
R1# show ip route
```

## ✅ Points clés
- Un lien **trunk** transporte plusieurs VLANs avec le tag 802.1Q
- Chaque sous-interface correspond à un VLAN et agit comme gateway
- La commande `encapsulation dot1Q` est obligatoire sur les sous-interfaces
