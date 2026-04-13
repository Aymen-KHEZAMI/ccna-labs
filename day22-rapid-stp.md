# Day 22 – Rapid STP (RSTP)

## 🎯 Objectifs
- Activer et configurer RSTP (802.1w)
- Observer la convergence rapide par rapport au STP classique
- Comprendre les nouveaux rôles et états de ports RSTP

## 🖧 Topologie
```
        SW1 (Root)
       /    \
     SW2 ── SW3
```

## ⚙️ Commandes essentielles

```bash
# Activer RSTP (Rapid PVST+ sur Cisco)
SW1(config)# spanning-tree mode rapid-pvst

# Vérifier le mode STP actif
SW1# show spanning-tree summary
SW1# show spanning-tree vlan 1

# Vérifier la convergence rapide
SW1# show spanning-tree vlan 1 detail
```

## 📊 Comparaison STP vs RSTP

| Critère | STP (802.1D) | RSTP (802.1w) |
|---------|-------------|----------------|
| Convergence | 30–50 secondes | < 1 seconde |
| États de port | 5 états | 3 états |
| Mécanisme | Timer-based | Négociation active |

## 📊 États des ports RSTP

| État | Description |
|------|-------------|
| Discarding | Remplace Blocking + Listening |
| Learning | Apprend les MAC, ne transfère pas |
| Forwarding | Transfère le trafic |

## ✅ Points clés
- **Rapid PVST+** est le mode recommandé sur les équipements Cisco modernes
- RSTP utilise une négociation **proposal/agreement** pour converger rapidement
- Les ports Edge (PortFast) passent immédiatement en Forwarding sans négociation
