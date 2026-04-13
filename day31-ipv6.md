# Day 31 – IPv6 Configuration (Part 1)

## 🎯 Objectifs
- Configurer des adresses IPv6 statiques sur des routeurs et hôtes
- Comprendre EUI-64 pour la génération automatique d'adresse
- Vérifier la connectivité IPv6 et les adresses link-local

## 🖧 Topologie
```
PC1 ── R1 ── R2 ── PC2
  (IPv6)       (IPv6)
```

## ⚙️ Commandes essentielles

```bash
# Activer le routage IPv6
R1(config)# ipv6 unicast-routing

# Configurer une adresse IPv6 statique
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ipv6 address 2001:db8:1::1/64
R1(config-if)# no shutdown

# Adresse EUI-64 (générée automatiquement depuis la MAC)
R1(config-if)# ipv6 address 2001:db8:1::/64 eui-64

# Adresse link-local manuelle
R1(config-if)# ipv6 address fe80::1 link-local

# Route statique IPv6
R1(config)# ipv6 route 2001:db8:2::/64 2001:db8:12::2

# Route par défaut IPv6
R1(config)# ipv6 route ::/0 2001:db8:12::2

# Vérification
R1# show ipv6 interface brief
R1# show ipv6 route
R1# ping 2001:db8:2::1
```

## 📊 Types d'adresses IPv6

| Type | Préfixe | Description |
|------|---------|-------------|
| Global Unicast | 2000::/3 | Équivalent IPv4 public |
| Link-Local | fe80::/10 | Communication sur le lien local uniquement |
| Loopback | ::1/128 | Équivalent 127.0.0.1 |
| Multicast | ff00::/8 | Remplace le broadcast |
| Unique Local | fc00::/7 | Équivalent RFC1918 (privé) |

## ✅ Points clés
- Chaque interface IPv6 a automatiquement une adresse **link-local** (fe80::/10)
- **EUI-64** dérive l'adresse à partir de la MAC (inserting ff:fe au milieu et flip bit U/L)
- `ipv6 unicast-routing` est obligatoire pour que le routeur transfère les paquets IPv6
- IPv6 utilise **NDP** (Neighbor Discovery Protocol) à la place d'ARP
