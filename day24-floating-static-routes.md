# Day 24 – Floating Static Routes

## 🎯 Objectifs
- Configurer une route de backup via une distance administrative élevée
- Simuler un basculement automatique en cas de panne du lien principal
- Comprendre le rôle de l'Administrative Distance (AD)

## 🖧 Topologie
```
         [Lien principal - Serial]
R1 ════════════════════════════ R2
 \                              /
  [Lien backup - autre chemin]
```

## ⚙️ Commandes essentielles

```bash
# Route principale (AD par défaut = 1)
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2

# Route flottante (AD élevée = 5 → utilisée seulement si la principale disparaît)
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.1.2 5

# Vérifier la table de routage (seule la route AD=1 apparaît)
R1# show ip route

# Simuler une panne du lien principal
R1(config)# interface Serial0/0/0
R1(config-if)# shutdown

# Vérifier que la route flottante prend le relais
R1# show ip route
```

## 📊 Administrative Distance par défaut

| Source | AD |
|--------|----|
| Connected | 0 |
| Static | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

## ✅ Points clés
- La route flottante n'apparaît dans la table de routage que si la route principale disparaît
- L'AD de la route flottante doit être **supérieure** à l'AD de la route principale
- Utile pour les liens de backup (ADSL, 4G) derrière un lien principal dédié
