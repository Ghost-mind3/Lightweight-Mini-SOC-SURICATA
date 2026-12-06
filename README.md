
# Lightweight Mini-SOC

**Laboratoire mini-SOC open source basé sur Suricata et EveBox, conçu pour fonctionner avec des ressources matérielles limitées.**

## Présentation

Ce projet est né d'une question simple : est-il possible de mettre en place un laboratoire SOC fonctionnel avec une machine disposant de seulement 8 Go de RAM ?

Plutôt que de chercher à déployer une infrastructure lourde, l'objectif est de construire un environnement léger permettant de comprendre et de pratiquer certains mécanismes essentiels d'un SOC : la supervision, la détection d'activités suspectes, la centralisation des alertes et l'analyse des événements de sécurité.

Le laboratoire repose sur **Debian, Suricata, EveBox et SQLite**. Il intègre également DVWA comme application volontairement vulnérable pour réaliser des scénarios de test dans un environnement contrôlé.

## Architecture technique

L'architecture du mini-SOC repose sur une machine Debian qui héberge Suricata et EveBox. Les activités générées depuis la machine de test sont observées par Suricata, qui analyse le trafic et produit des événements. Ces derniers sont ensuite exploités dans EveBox pour faciliter leur consultation et leur analyse.

```mermaid
flowchart LR
    subgraph TEST["Sources d'activité"]
        A["Machine de test<br/>Nmap · Gobuster<br/>SQLmap · dig"]
        B["Application vulnérable<br/>DVWA"]
    end

    subgraph SOC["Serveur SOC - Debian"]
        C["Suricata 7<br/>Analyse et détection"]
        D[("EVE JSON<br/>Journalisation")]
        E["EveBox<br/>Centralisation et visualisation"]
        F[("SQLite<br/>Stockage")]

        C --> D
        D --> E
        E <--> F
    end

    G["Analyste SOC<br/>Consultation et analyse"]

    A -->|"Trafic de test"| C
    B -->|"Trafic Web"| C
    E --> G

    classDef source fill:#fff0ed,stroke:#e76f51,color:#222
    classDef security fill:#eaf2ff,stroke:#2878d0,color:#222
    classDef analyst fill:#e9f8ef,stroke:#29965b,color:#222

    class A,B source
    class C,D,E,F security
    class G analyst
```

### Composants utilisés

| Composant | Rôle |
|---|---|
| Debian | Système d'exploitation du serveur SOC |
| Suricata 7 | Analyse du trafic réseau et détection |
| EveBox | Visualisation et analyse des événements Suricata |
| SQLite | Stockage des données d'EveBox |
| DVWA | Application vulnérable utilisée comme cible de test |
| Nmap, Gobuster, SQLmap, dig | Outils utilisés pour générer les scénarios de test |

## Objectifs du projet

- Construire un mini-SOC avec des outils open source.
- Limiter l'utilisation des ressources matérielles.
- Configurer Suricata pour détecter différentes activités suspectes sur le réseau.
- Centraliser et visualiser les alertes avec EveBox.
- Créer et tester des règles de détection personnalisées.
- Reproduire des scénarios d'attaque dans un environnement de laboratoire.
- Comprendre le cheminement d'un événement, de sa génération jusqu'à son analyse.

## Fonctionnalités mises en place

- Détection d'activités de reconnaissance réseau avec Nmap.
- Détection de connexions SSH répétées depuis une même source.
- Détection de requêtes DNS anormalement longues.
- Détection de tentatives d'accès à certains chemins Web sensibles.
- Détection de motifs associés aux injections SQL.
- Centralisation des alertes dans EveBox.
- Consultation et analyse des événements enregistrés.

Les règles sont personnalisées et testées dans le laboratoire. Elles constituent des mécanismes de détection ciblés et ne couvrent pas toutes les variantes des techniques mentionnées.

## Organisation du dépôt

```text
lightweight-mini-soc/
│
├── README.md
│
├── labs-setup/
│   ├── README.md
│   └── screenshots/
│
├── evebox/
│   ├── README.md
│   └── screenshots/
│
├── detection-rules/
│   ├── README.md
│   └── screenshots/
│
└── detection-tests/
    ├── README.md
    └── screenshots/
```

### Documentation

- **[labs-setup](./labs-setup/README.md)** : architecture du laboratoire, préparation des machines virtuelles, configuration réseau, installation et configuration initiale de Suricata en mode IDS.
- **[evebox](./evebox/README.md)** : installation et configuration d'EveBox, utilisation de SQLite et exploitation des événements EVE JSON.
- **[detection-rules](./detection-rules/README.md)** : présentation des règles Suricata personnalisées et de leur fonctionnement.
- **[detection-tests](./detection-tests/README.md)** : scénarios de test, commandes utilisées, alertes générées et résultats observés.

## Limites du laboratoire

Ce projet est une base pédagogique orientée principalement vers la supervision réseau et la détection avec Suricata.

Il ne constitue pas une plateforme SOC complète. La collecte centralisée des journaux de plusieurs systèmes, la gestion structurée des incidents et la réponse automatisée ne sont pas encore couvertes dans cette première version.

Le laboratoire est actuellement exploité en mode IDS. Les tests en mode IPS feront l'objet d'une étape complémentaire.

## Environnement de test

Les tests sont réalisés dans un réseau de laboratoire isolé, avec des machines virtuelles et une application volontairement vulnérable.

Les scénarios présentés dans ce dépôt sont destinés à un usage pédagogique et doivent être reproduits uniquement dans un environnement autorisé.

## Contribution

Les suggestions, améliorations de règles et retours d'expérience sont les bienvenus. L'objectif est de faire évoluer progressivement ce laboratoire et de le rendre reproductible par d'autres passionnés de cybersécurité.

## Licence

Libre et éducative.
