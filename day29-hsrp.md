# Day 29 – HSRP Configuration

## 🎯 Objectifs
- Configurer HSRP (Hot Standby Router Protocol) pour la redondance de passerelle
- Définir un routeur actif et un routeur standby
- Tester le basculement automatique en cas de panne

## 🖧 Topologie
```
         R1 (Active)
        /
PC1 ──SW1        [Internet]
        \
         R2 (Standby)
```
Les PCs utilisent une IP virtuelle commune comme gateway. R1 gère le trafic, R2 prend le relais si R1 tombe.

## ⚙️ Commandes essentielles

```bash
# Configurer HSRP sur R1 (Active)
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.2 255.255.255.0
R1(config-if)# standby 1 ip 192.168.1.1          # IP virtuelle partagée
R1(config-if)# standby 1 priority 110            # priorité haute = Active
R1(config-if)# standby 1 preempt                 # reprend le rôle Active si revient
R1(config-if)# no shutdown

# Configurer HSRP sur R2 (Standby)
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip address 192.168.1.3 255.255.255.0
R2(config-if)# standby 1 ip 192.168.1.1          # même IP virtuelle
R2(config-if)# standby 1 priority 90             # priorité basse = Standby
R2(config-if)# standby 1 preempt
R2(config-if)# no shutdown

# Tracking d'interface (baisse la priorité si le lien WAN tombe)
R1(config-if)# standby 1 track GigabitEthernet0/1 30

# Vérification
R1# show standby
R1# show standby brief
```

## 📊 États HSRP

| État | Description |
|------|-------------|
| Active | Répond aux requêtes ARP, transfère le trafic |
| Standby | En attente, surveille l'Active via hello |
| Listen | Connaît l'IP virtuelle, ni Active ni Standby |
| Speak | Participe à l'élection |
| Init | Démarrage |

## ✅ Points clés
- L'**IP virtuelle** est la gateway configurée sur les hôtes — elle ne change jamais
- `preempt` permet au routeur de récupérer le rôle Active après un retour en ligne
- Le **tracking** permet de basculer si le lien upstream (WAN) tombe, même si l'interface LAN est up
- HSRP v2 supporte IPv6 et plus de groupes que v1
