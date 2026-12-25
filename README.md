# Mini-SOC Wazuh – Détecter, analyser et traiter les attaques visant une PME fictive

![Statut](https://img.shields.io/badge/statut-en%20cours-orange)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.14-blue)
![MITRE ATT&CK](https://img.shields.io/badge/r%C3%A9f%C3%A9rentiel-MITRE%20ATT%26CK-red)

> **Projet en cours, phase de préparation.** Ce README présente l'architecture cible et le plan de travail. Les configurations, captures et résultats seront ajoutés au fil des étapes.

## Contexte

Mtech est une **PME fictive** d'une cinquantaine d'employés. Elle utilise des serveurs Linux et des postes Windows, mais n'a ni équipe de sécurité ni supervision centralisée. Ses logs restent dispersés, et une attaque peut passer inaperçue.

**Problématique :** comment une PME aux moyens limités peut-elle détecter rapidement les cyberattaques, les analyser et y répondre à l'aide d'outils open source ?

## Objectifs

- Superviser au moins deux machines, une Linux et une Windows.
- Tester 5 à 8 scénarios d'attaque et en détecter au moins 80 %.
- Obtenir une alerte en moins d'une minute pour un brute force SSH.
- Rédiger 5 playbooks de niveau 1 et un rapport d'incident complet.

## Architecture cible

```mermaid
flowchart LR
    K["Kali Linux<br/>attaques simulées"]
    subgraph SUP["Machines supervisées"]
        L["Ubuntu Server<br/>agent Wazuh + Suricata"]
        W["Windows<br/>agent Wazuh + Sysmon"]
    end
    S["Serveur Wazuh<br/>collecte et corrélation"]
    C["Règles custom<br/>mapping MITRE ATT&CK"]
    D["Dashboard Wazuh<br/>alertes et KPI"]
    A["Analyste L1<br/>triage et playbooks"]
    R["Rapport d'incident"]
    K -->|scan, brute force| L
    K -->|échecs de connexion| W
    L -->|logs et alertes IDS| S
    W -->|événements| S
    C -->|détection adaptée à Mtech| S
    S -->|alertes| D
    D --> A
    A --> R
    S -.->|blocage d'IP| L
```

Toutes les machines seront placées sur un réseau isolé.

## Stack

| Outil | Rôle |
|---|---|
| Proxmox VE | Hébergement des machines virtuelles |
| Wazuh 4.14 | SIEM : collecte, corrélation et alertes |
| Suricata | Détection d'intrusion réseau |
| Sysmon | Journalisation avancée sous Windows |
| Kali Linux, Nmap, Hydra | Simulation d'attaques |

## Scénarios prévus

| # | Scénario | Technique MITRE ATT&CK | Statut |
|---|---|---|---|
| 1 | Scan de ports | T1046 | À faire |
| 2 | Brute force SSH | T1110 | À faire |
| 3 | Échecs de connexion répétés sous Windows | T1110 | À faire |
| 4 | Exécution PowerShell suspecte | T1059.001 | À faire |
| 5 | Création d'un compte local | T1136.001 | À faire |
| 6 | Dépôt du fichier de test EICAR | Test antivirus | À faire |

## Avancement

- [x] Définir la problématique, les objectifs et l'architecture cible
- [ ] Préparer les machines virtuelles et le réseau isolé
- [ ] Installer Wazuh et connecter l'agent Linux
- [ ] Intégrer Suricata
- [ ] Ajouter Windows et Sysmon
- [ ] Simuler les attaques et vérifier les alertes
- [ ] Créer et tester les règles custom liées à MITRE ATT&CK
- [ ] Construire le dashboard (alertes, KPI, techniques MITRE)
- [ ] Configurer le blocage automatique et rédiger les playbooks
- [ ] Mesurer les résultats et publier le rapport final

## Lancer le lab

Le guide d'installation sera publié une fois chaque étape testée.

## Résultats

Aucune mesure n'est disponible pour le moment. Cette section présentera :

- le taux de détection des scénarios testés ;
- le délai entre l'attaque et l'alerte ;
- le nombre de fausses alertes avant et après réglage.

## Cadre d'utilisation

Projet pédagogique. Les attaques seront simulées uniquement entre les machines du lab, sur un réseau isolé et avec l'autorisation du responsable de l'infrastructure. Aucun mot de passe, aucune clé ni donnée réelle ne sera publié.

## Auteur

**Mouad Lagzouli** – Étudiant en Bachelor 3 Administration d'infrastructures sécurisées (AIS) à IRIS Toulouse

[Profil GitHub](https://github.com/MouadLagzouli) · [Labs réseau et sécurité](https://github.com/MouadLagzouli/network-security-labs)
