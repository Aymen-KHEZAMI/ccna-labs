# Day 23 – EtherChannel

## 🎯 Objectifs
- Agréger plusieurs liens physiques en un seul lien logique
- Configurer EtherChannel avec LACP (802.3ad) et PAgP
- Vérifier le load balancing et la redondance

## 🖧 Topologie
```
SW1 ══════ SW2
    (4 liens physiques agrégés en 1 Port-Channel)
```

## ⚙️ Commandes essentielles

```bash
# EtherChannel avec LACP (standard IEEE)
SW1(config)# interface range GigabitEthernet0/1 - 2
SW1(config-if-range)# channel-group 1 mode active   # active = LACP
SW1(config-if-range)# channel-group 1 mode passive  # passive = répond seulement

# EtherChannel avec PAgP (propriétaire Cisco)
SW1(config-if-range)# channel-group 1 mode desirable  # initie PAgP
SW1(config-if-range)# channel-group 1 mode auto       # répond seulement

# EtherChannel statique (sans négociation)
SW1(config-if-range)# channel-group 1 mode on

# Configurer le Port-Channel comme trunk
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30

# Vérification
SW1# show etherchannel summary
SW1# show etherchannel port-channel
SW1# show interfaces port-channel 1
```

## 📊 Modes de négociation

| Mode | Protocole | Comportement |
|------|-----------|-------------|
| active | LACP | Initie la négociation |
| passive | LACP | Répond uniquement |
| desirable | PAgP | Initie la négociation |
| auto | PAgP | Répond uniquement |
| on | Aucun | Statique, pas de négociation |

## ✅ Points clés
- LACP est préféré car standard et interopérable (non-Cisco)
- Tous les ports du groupe doivent avoir la même vitesse, duplex et config VLAN
- STP voit le Port-Channel comme un seul lien logique
