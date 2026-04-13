# Day 11 – Troubleshooting Static Routes

## 🎯 Objectifs
- Diagnostiquer des problèmes de routage statique
- Identifier les erreurs courantes (mauvais masque, next-hop incorrect, interface down)
- Corriger les configurations défectueuses

## 🖧 Topologie
```
PC1 ── R1 ── R2 ── R3 ── PC2
```
Topologie identique au lab précédent avec des erreurs intentionnellement introduites.

## ⚙️ Commandes essentielles

```bash
# Vérifier la table de routage
R1# show ip route

# Vérifier l'état des interfaces
R1# show ip interface brief

# Tracer le chemin d'un paquet
R1# traceroute 192.168.3.1

# Tester la connectivité avec source précise
R1# ping 192.168.3.1 source GigabitEthernet0/0

# Vérifier une interface précise
R1# show interfaces GigabitEthernet0/1

# Supprimer une route incorrecte
R1(config)# no ip route 192.168.3.0 255.255.255.0 192.168.12.3
```

## ✅ Points clés
- Vérifier toujours l'état `up/up` des interfaces avant de chercher une erreur de config
- Un next-hop injoignable rend la route inutilisable
- `traceroute` permet d'identifier exactement où le paquet est bloqué
