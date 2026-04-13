# Day 15 – VLSM (Variable Length Subnet Masking)

## 🎯 Objectifs
- Découper un espace d'adressage de façon optimale avec VLSM
- Attribuer les bons masques selon le nombre d'hôtes requis par sous-réseau
- Configurer les interfaces en conséquence

## 🖧 Topologie
```
       [LAN A /25]     [LAN B /26]
PC1 ──── R1 ──────────── R2 ──── PC2
          \              /
           [Lien P-à-P /30]
```

## 📐 Exemple de plan d'adressage VLSM

| Sous-réseau | Adresse réseau | Masque | Hôtes utiles |
|-------------|---------------|--------|--------------|
| LAN A       | 192.168.1.0   | /25    | 126          |
| LAN B       | 192.168.1.128 | /26    | 62           |
| Lien R1-R2  | 192.168.1.192 | /30    | 2            |

## ⚙️ Commandes essentielles

```bash
# Configurer une interface avec masque VLSM
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.128
R1(config-if)# no shutdown

# Lien point à point /30
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 192.168.1.193 255.255.255.252
R1(config-if)# no shutdown

# Vérification
R1# show ip interface brief
R1# show ip route
```

## ✅ Points clés
- VLSM permet d'éviter le gaspillage d'adresses IP
- Commencer par les sous-réseaux les plus grands pour optimiser l'allocation
- Les liens point-à-point utilisent un /30 (2 hôtes utiles)
