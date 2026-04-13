# Day 34 – Standard ACLs

## 🎯 Objectifs
- Créer des ACLs standard pour filtrer le trafic basé sur l'IP source
- Appliquer les ACLs sur les bonnes interfaces dans le bon sens
- Comprendre le traitement séquentiel et le deny implicite

## 🖧 Topologie
```
PC1 (192.168.1.10) ──┐
                      R1 ── Serveur (192.168.3.1)
PC2 (192.168.2.10) ──┘
```
Objectif : bloquer PC2 et autoriser PC1 à accéder au serveur.

## ⚙️ Commandes essentielles

```bash
# ACL standard numérotée (1-99)
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# access-list 1 deny 192.168.2.0 0.0.0.255
# Le deny any implicite est toujours présent en fin d'ACL

# ACL standard nommée (recommandée)
R1(config)# ip access-list standard BLOCK_PC2
R1(config-std-nacl)# permit 192.168.1.0 0.0.0.255
R1(config-std-nacl)# deny 192.168.2.0 0.0.0.255
R1(config-std-nacl)# permit any

# Appliquer l'ACL sur une interface
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip access-group BLOCK_PC2 out   # out = trafic sortant de l'interface

# Vérification
R1# show access-lists
R1# show ip interface GigabitEthernet0/1
```

## 📌 Règle de placement

> **ACL standard → placer au plus près de la destination**  
> (car elle filtre uniquement sur l'IP source, pas la destination)

## ✅ Points clés
- Les ACLs sont lues **séquentiellement** — la première règle qui correspond s'applique
- Il y a toujours un **deny any implicite** à la fin de toute ACL
- Les ACLs **numérotées** (1-99) sont standard, **nommées** sont plus lisibles et modifiables
- `in` = trafic entrant sur l'interface, `out` = trafic sortant
