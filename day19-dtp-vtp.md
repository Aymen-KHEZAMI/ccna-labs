# Day 19 – DTP & VTP

## 🎯 Objectifs
- Comprendre et configurer DTP (Dynamic Trunking Protocol)
- Configurer VTP (VLAN Trunking Protocol) pour propager les VLANs
- Identifier les risques de VTP et bonnes pratiques

## 🖧 Topologie
```
SW1 (VTP Server) ══ SW2 (VTP Client) ══ SW3 (VTP Client)
```

## ⚙️ Commandes essentielles

```bash
# --- DTP ---
# Forcer le mode trunk (désactive DTP)
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate

# Mode dynamic desirable (initie le trunk)
SW1(config-if)# switchport mode dynamic desirable

# --- VTP ---
# Configurer le serveur VTP
SW1(config)# vtp mode server
SW1(config)# vtp domain CCNA
SW1(config)# vtp password cisco123

# Configurer un client VTP
SW2(config)# vtp mode client
SW2(config)# vtp domain CCNA
SW2(config)# vtp password cisco123

# Mode transparent (ne propage pas, ne reçoit pas)
SW3(config)# vtp mode transparent

# Vérification
SW1# show vtp status
SW1# show vlan brief
SW2# show vlan brief
```

## ✅ Points clés
- DTP est activé par défaut sur les switches Cisco — bonne pratique : le désactiver avec `nonegotiate`
- VTP propage automatiquement les VLANs du serveur vers les clients
- Risque VTP : un switch avec un numéro de révision plus élevé peut écraser la base VLAN
- Bonne pratique : utiliser VTP mode **transparent** ou **off** en production
