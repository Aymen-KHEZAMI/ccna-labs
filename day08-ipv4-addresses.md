# Day 8 – IPv4 Addresses

## 🎯 Objectifs
- Comprendre la structure d'une adresse IPv4 (classes, masques)
- Attribuer des adresses IP aux interfaces de routeurs
- Vérifier la connectivité entre hôtes

## 🖧 Topologie
```
PC1 ── R1 ── R2 ── PC2
```
- PC1 et PC2 dans des sous-réseaux différents
- R1 et R2 reliés par un lien point-à-point

## ⚙️ Commandes essentielles

```bash
# Configurer une interface avec une adresse IP
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown

# Vérification
R1# show ip interface brief
R1# show interfaces GigabitEthernet0/0

# Test de connectivité
R1# ping 192.168.1.2
```

## ✅ Points clés
- Une interface doit être en état `up/up` pour transmettre du trafic
- Le masque réseau définit la portion réseau et hôte de l'adresse
- `no shutdown` est indispensable pour activer une interface Cisco
