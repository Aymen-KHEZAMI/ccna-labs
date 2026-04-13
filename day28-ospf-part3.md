# Day 28 – OSPF Part 3

## 🎯 Objectifs
- Configurer OSPF multi-area
- Comprendre le rôle de l'ABR (Area Border Router)
- Configurer la summarization inter-area

## 🖧 Topologie
```
[Area 1]        [Area 0 - Backbone]        [Area 2]
R1 ── R2 ──── R3 (ABR) ── R4 ── R5 (ABR) ── R6 ── R7
```

## ⚙️ Commandes essentielles

```bash
# Routeur interne area 1
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 1

# ABR (appartient à area 0 et area 1)
R3(config)# router ospf 1
R3(config-router)# router-id 3.3.3.3
R3(config-router)# network 10.0.12.0 0.0.0.3 area 1
R3(config-router)# network 10.0.34.0 0.0.0.3 area 0

# Summarization sur l'ABR (réduit le nombre de LSA envoyés vers area 0)
R3(config-router)# area 1 range 192.168.0.0 255.255.0.0

# Vérification
R3# show ip ospf database
R3# show ip ospf border-routers
R4# show ip route ospf
```

## 📊 Types de routeurs OSPF

| Type | Rôle |
|------|------|
| Internal Router | Toutes interfaces dans la même area |
| ABR | Connecté à plusieurs areas dont area 0 |
| ASBR | Redistribue des routes externes dans OSPF |
| Backbone Router | Au moins une interface dans area 0 |

## ✅ Points clés
- L'**area 0** (backbone) est obligatoire — toutes les autres areas doivent y être connectées
- L'**ABR** génère des LSA de type 3 pour annoncer les réseaux entre areas
- La **summarization** sur l'ABR réduit la taille des tables de routage et la charge CPU
