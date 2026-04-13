# Day 11 – Configuring Static Routes

## 🎯 Objectifs
- Configurer des routes statiques sur des routeurs Cisco
- Comprendre la différence entre next-hop et exit interface
- Assurer la communication entre réseaux non directement connectés

## 🖧 Topologie
```
PC1 ── R1 ──── R2 ──── R3 ── PC2
       .1    .2  .1   .2
    192.168.12.x    192.168.23.x
```

## ⚙️ Commandes essentielles

```bash
# Route statique via next-hop IP
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.12.2

# Route statique via exit interface
R1(config)# ip route 192.168.3.0 255.255.255.0 GigabitEthernet0/1

# Route statique par défaut
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.12.2

# Vérification
R1# show ip route
R1# show ip route static
R1# ping 192.168.3.1 source 192.168.1.1
```

## ✅ Points clés
- Next-hop est préférable à exit interface pour les liens Ethernet (évite l'ARP proxy)
- La route par défaut `0.0.0.0/0` est le dernier recours (gateway of last resort)
- Une route statique n'est active que si l'interface de sortie est `up`
