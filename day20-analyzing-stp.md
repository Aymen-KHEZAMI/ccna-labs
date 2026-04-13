# Day 20 – Analyzing STP

## 🎯 Objectifs
- Observer le comportement du Spanning Tree Protocol dans une topologie redondante
- Identifier le Root Bridge, les Designated Ports et les Blocked Ports
- Comprendre comment STP évite les boucles L2

## 🖧 Topologie
```
        SW1
       /    \
     SW2 ── SW3
```
Topologie triangulaire avec redondance — STP bloque un port pour éviter la boucle.

## ⚙️ Commandes essentielles

```bash
# Observer STP sur un switch
SW1# show spanning-tree
SW1# show spanning-tree vlan 1

# Identifier le Root Bridge
SW1# show spanning-tree | include Root

# Voir le rôle et l'état de chaque port
SW1# show spanning-tree detail

# Voir le Bridge ID
SW1# show spanning-tree bridge
```

## 📊 États des ports STP

| État | Description |
|------|-------------|
| Blocking | Reçoit les BPDUs, ne transfère pas de trafic |
| Listening | Traite les BPDUs, prépare la transition |
| Learning | Apprend les adresses MAC |
| Forwarding | Transfère le trafic normalement |
| Disabled | Port administrativement désactivé |

## ✅ Points clés
- Le Root Bridge est élu selon le Bridge ID le plus bas (priorité + MAC)
- Priorité par défaut : **32768** — modifier avec des multiples de 4096
- Le port bloqué reprend si le chemin principal tombe (convergence STP ~30-50s)
