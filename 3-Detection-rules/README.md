
# Règles de détection personnalisées

## 1. Présentation

Suricata utilise des règles pour identifier des activités correspondant à des comportements potentiellement suspects sur le réseau.

Dans ce laboratoire, des règles personnalisées ont été créées pour détecter plusieurs types d'activités : reconnaissance réseau, connexions SSH répétées, requêtes DNS inhabituelles et attaques ciblant une application Web.

L'objectif est de comprendre comment fonctionnent les règles de détection, comment les adapter à un environnement et comment vérifier leur déclenchement à partir de tests contrôlés.

## 2. Emplacement des règles

Les règles personnalisées sont regroupées dans le fichier :

```bash
/var/lib/suricata/rules/mini-soc.rules
```

Pour modifier ce fichier :

```bash
sudo nano /var/lib/suricata/rules/mini-soc.rules
```

Le chemin du fichier est déclaré dans la configuration principale de Suricata :

```text
/etc/suricata/suricata.yaml
```

## 3. Organisation des règles

Chaque règle possède notamment :

- **Action :** indique ce que Suricata doit faire lorsqu'une correspondance est détectée.
- **Protocole :** précise le protocole réseau concerné.
- **Source et destination :** définissent les adresses et ports concernés.
- **Options :** regroupent les conditions de détection.
- **SID :** identifiant unique de la règle.
- **Rev :** numéro de révision de la règle.

Dans ce laboratoire, les règles utilisent principalement l'action `alert`, qui permet de générer une alerte lorsqu'une activité correspond aux conditions définies.

## 4. Règles personnalisées

### 4.1. Détection d'un scan SYN

**SID : 100001**

Cette règle permet de détecter une activité caractérisée par l'envoi répété de paquets TCP SYN depuis une même adresse source.

```suricata
alert tcp any any -> $HOME_NET any (msg:"[Mini-SOC] TCP SYN Scan Activity Detected"; flags:S; ack:0; flow:stateless; detection_filter:track by_src, count 10, seconds 60; classtype:attempted-recon; sid:100001; rev:2;)
```

**Fonctionnement :**

La règle surveille les paquets TCP SYN à destination du réseau interne. Elle déclenche une alerte lorsqu'une même source atteint le seuil de 10 paquets en 60 secondes.

**Intérêt SOC :**

Ce type de détection aide à repérer des activités de reconnaissance réseau pouvant précéder une tentative d'intrusion.

### 4.2. Détection de connexions SSH répétées

**SID : 100005**

Cette règle surveille les connexions SSH répétées vers les systèmes du réseau interne.

```suricata
alert ssh any any -> $HOME_NET 22 (msg:"[Mini-SOC] Possible SSH Brute Force - Repeated SSH Sessions"; detection_filter:track by_src, count 5, seconds 60; classtype:attempted-admin; sid:100005; rev:1;)
```

**Fonctionnement :**

Une alerte est générée lorsqu'une même adresse source établit au moins cinq sessions SSH sur une période de 60 secondes.

**Intérêt SOC :**

Des connexions SSH répétées peuvent signaler une tentative d'accès non autorisé ou une activité d'administration inhabituelle.

Cette règle détecte la répétition des connexions, mais ne permet pas à elle seule de confirmer des échecs d'authentification ou une attaque par force brute.

### 4.3. Détection de requêtes DNS longues

**SID : 100006**

Cette règle recherche des noms de domaine contenant une longue séquence de caractères alphanumériques, de tirets ou de caractères de soulignement.

```suricata
alert dns any any -> any any (msg:"[Mini-SOC] Suspicious Long DNS Query"; dns.query; pcre:"/^[A-Za-z0-9_-]{40,}\./"; classtype:bad-unknown; sid:100006; rev:1;)
```

**Fonctionnement :**

La règle examine le nom demandé dans une requête DNS. Elle déclenche une alerte lorsqu'une séquence d'au moins 40 caractères correspondant au motif défini est détectée avant le premier point.

**Intérêt SOC :**

Des noms de domaine anormalement longs peuvent être observés dans certaines techniques de tunneling DNS ou de communication avec une infrastructure malveillante.

Cette règle constitue un indicateur à examiner et ne permet pas, à elle seule, de confirmer un tunneling DNS.

### 4.4. Détection d'accès à des chemins Web sensibles

**SID : 100007**

Cette règle surveille les requêtes HTTP visant certains chemins sensibles.

```suricata
alert http any any -> $HOME_NET 80 (msg:"[Mini-SOC] - Possible Web Sensitive Path Access or Directory Enumeration"; flow:established,to_server; http.uri; pcre:"/\/(admin|backup|config|includes|docs)(\/|$)/i"; classtype:web-application-attack; sid:100007; rev:2;)
```

**Fonctionnement :**

La règle examine l'URI des requêtes HTTP et recherche certains chemins pouvant correspondre à des répertoires sensibles.

**Intérêt SOC :**

Ce type d'activité peut être associé à une tentative de découverte de répertoires ou de ressources exposées sur une application Web.

### 4.5. Détection d'une tentative d'injection SQL

**SID : 100013**

Cette règle recherche un motif associé à une injection SQL utilisant `UNION SELECT` dans l'URI HTTP.

```suricata
alert http any any -> $HOME_NET 80 (msg:"[Mini-SOC] - Possible SQL Injection UNION SELECT"; flow:established,to_server; http.uri.raw; content:"UNION%20SELECT"; nocase; classtype:web-application-attack; sid:100013; rev:3;)
```

**Fonctionnement :**

La règle inspecte l'URI HTTP brute et recherche la séquence `UNION SELECT`, en ignorant la différence entre majuscules et minuscules.

**Intérêt SOC :**

Cette détection permet de repérer certaines requêtes pouvant correspondre à une tentative d'exploitation d'une vulnérabilité SQL.

Elle ne couvre pas toutes les techniques d'injection SQL.

![Detection rules](screenshot/Mini-SOC-Suricata-rules.png)

## 5. Vérification des règles

Après chaque modification du fichier, il est nécessaire de vérifier que la configuration de Suricata est valide.

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Cette commande permet notamment de vérifier le chargement des règles et de détecter les erreurs de syntaxe.

Pour consulter les alertes générées :

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json
```

Les alertes peuvent également être consultées depuis l'interface Web d'EveBox.

## 6. Limites des règles

Les règles présentées dans ce laboratoire sont conçues pour détecter des motifs et comportements précis.

Une alerte ne signifie pas systématiquement qu'une attaque a réussi ou qu'un système est compromis.

L'analyse doit tenir compte du contexte, de la source du trafic et des autres événements observés.

Ces règles ne couvrent pas toutes les techniques d'attaque et peuvent nécessiter des ajustements selon le réseau surveillé.

## 7. Résultat attendu

À travers ces règles personnalisées, le laboratoire permet de travailler sur plusieurs catégories de détection :

- Reconnaissance réseau avec les paquets TCP SYN.
- Connexions SSH répétées.
- Requêtes DNS présentant des caractéristiques inhabituelles.
- Accès à des chemins Web sensibles.
- Motifs associés à certaines tentatives d'injection SQL.

La prochaine étape consiste à reproduire ces activités dans un environnement de test et à vérifier les alertes générées par Suricata.

