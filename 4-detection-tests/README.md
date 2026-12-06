
# Tests des règles de détection

## 1. Présentation

Cette partie présente les tests réalisés pour vérifier le fonctionnement des règles personnalisées de Suricata.

Les tests ont été effectués dans un environnement de laboratoire isolé, avec une machine dédiée aux opérations de test et une application Web volontairement vulnérable : DVWA (Damn Vulnerable Web Application).

L'objectif est de générer différentes activités réseau, de vérifier leur détection par Suricata et de consulter les alertes depuis EveBox.

Pour chaque scénario, deux éléments sont présentés :

- La commande utilisée pour générer l'activité.
- L'alerte correspondante dans le fichier `fast.log`.

## 2. Environnement de test

| Élément | Adresse / Rôle |
|---|---|
| Serveur Mini-SOC | `192.168.32.159` |
| Machine de test | `192.168.32.137` |
| Serveur Web DVWA | `192.168.32.160` |
| Interface EveBox | `http://192.168.32.159:5636` |
| Application DVWA | `http://192.168.32.160/DVWA/` |

Les tests ont été réalisés sur des systèmes contrôlés appartenant au laboratoire.

## 3. Test de reconnaissance réseau avec Nmap

### Objectif

Vérifier que Suricata détecte une activité caractérisée par l'envoi répété de paquets TCP SYN vers le réseau surveillé.

### Exécution du test

Depuis la machine de test, lancer un scan SYN sur la machine DVWA :

```bash
nmap -sS -p 1-1000 192.168.32.160
```

**Capture de l'exécution :**

![Exécution du scan Nmap](screenshots/nmap-test.png)

### Détection dans les journaux Suricata

Consulter le fichier `fast.log` sur le serveur Mini-SOC :

```bash
sudo tail -f /var/log/suricata/fast.log
```

**Capture de l'alerte :**

![Alerte Nmap dans fast.log](screenshots/nmap-fastlog.png)

### Analyse

Suricata détecte l'activité de reconnaissance réseau lorsque le nombre de paquets TCP SYN observés depuis une même source atteint le seuil défini dans la règle SID `100001`.

Cette alerte permet de repérer une activité pouvant correspondre à un scan de ports.

## 4. Test de connexions SSH répétées

### Objectif

Vérifier le déclenchement de la règle qui surveille les connexions SSH répétées vers le réseau interne.

### Exécution du test

Plusieurs connexions SSH sont établies depuis la machine de test vers un système disposant du service SSH.

La règle SID `100005` surveille ces connexions et déclenche une alerte lorsque le seuil de cinq sessions en 60 secondes est atteint.

**Capture de l'exécution :**

![Test de connexions SSH répétées](screenshots/ssh-test.png)

### Détection dans les journaux Suricata

Sur le serveur Mini-SOC, consulter les alertes :

```bash
sudo tail -f /var/log/suricata/fast.log
```

**Capture de l'alerte :**

![Alerte SSH dans fast.log](screenshots/ssh-fastlog.png)

### Analyse

L'alerte indique que plusieurs sessions SSH ont été observées depuis une même adresse source sur une courte période.

Ce comportement peut justifier une vérification des accès d'administration à distance.

La règle détecte la répétition des connexions, mais ne confirme pas à elle seule des échecs d'authentification ou une attaque par force brute.

## 5. Test de requête DNS inhabituelle

### Objectif

Vérifier que Suricata détecte une requête DNS contenant un nom de domaine particulièrement long.

### Exécution du test

Depuis la machine de test, exécuter :

```bash
dig aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa.example.com
```

Le domaine `example.com` est réservé aux exemples. La réponse DNS n'est pas déterminante pour ce test : c'est la requête observée qui est examinée.

**Capture de l'exécution :**

![Test de requête DNS avec dig](screenshots/dns-test.png)

### Détection dans les journaux Suricata

Consulter le fichier `fast.log` :

```bash
sudo tail -f /var/log/suricata/fast.log
```

**Capture de l'alerte :**

![Alerte DNS dans fast.log](screenshots/dns-fastlog.png)

### Analyse

La règle SID `100006` examine le nom demandé dans la requête DNS et recherche une séquence d'au moins 40 caractères correspondant au motif configuré.

Une requête DNS anormalement longue peut être un indicateur intéressant à examiner, notamment dans le contexte de certaines techniques de tunneling DNS.

Cependant, cette caractéristique ne suffit pas à confirmer une activité malveillante.

## 6. Test d'énumération de répertoires Web avec Gobuster

### Objectif

Vérifier la détection des requêtes HTTP visant des chemins Web sensibles.

### Exécution du test

Gobuster est utilisé pour rechercher des répertoires et fichiers accessibles sur l'application DVWA.

Depuis la machine de test :

```bash
gobuster dir -u http://192.168.32.160/DVWA/ -w web-paths.txt -t 3
```

Le fichier `web-paths.txt` contient les chemins utilisés pendant le test.

**Capture de l'exécution :**

![Test d'énumération Web avec Gobuster](screenshots/gobuster-test.png)

### Détection dans les journaux Suricata

Sur le serveur Mini-SOC :

```bash
sudo tail -f /var/log/suricata/fast.log
```

**Capture de l'alerte :**

![Alerte Gobuster dans fast.log](screenshots/gobuster-fastlog.png)

### Analyse

La règle SID `100007` recherche certains chemins sensibles dans les URI des requêtes HTTP.

Lorsqu'une requête correspond au motif configuré, Suricata génère une alerte.

Ce test permet d'observer la détection de certaines activités de découverte de ressources Web.

Toutes les requêtes envoyées par Gobuster ne déclenchent pas nécessairement une alerte : seules celles qui correspondent aux conditions de la règle sont concernées.

## 7. Test d'injection SQL avec SQLmap

### Objectif

Vérifier la détection d'une requête HTTP contenant un motif associé à une injection SQL.

### Exécution du test

SQLmap est utilisé pour tester la présence de vulnérabilités d'injection SQL sur l'application DVWA.

Depuis la machine de test :

```bash
sqlmap -u "http://192.168.32.160/DVWA/vulnerabilities/sqli/?id=1&Submit=Submit" --cookie="PHPSESSID=<SESSION_ID>; security=low" -p id --batch --level=1 --risk=1
```

Remplacer `<SESSION_ID>` par la valeur de session obtenue depuis le navigateur.

Ne pas publier de véritable cookie de session dans le dépôt GitHub.

**Capture de l'exécution :**

![Test d'injection SQL avec SQLmap](screenshots/sqlmap-test.png)

### Détection dans les journaux Suricata

Sur le serveur Mini-SOC :

```bash
sudo tail -f /var/log/suricata/fast.log
```

**Capture de l'alerte :**

![Alerte SQL injection dans fast.log](screenshots/sqlmap-fastlog.png)

### Analyse

La règle SID `100013` recherche le motif `UNION SELECT` dans l'URI HTTP brute.

Pendant le test, SQLmap a identifié des possibilités d'injection SQL sur le paramètre `id` de DVWA. Suricata a également observé les requêtes HTTP générées et déclenché la règle lorsque le motif recherché était présent.

Cette règle cible un motif précis et ne couvre pas toutes les techniques d'injection SQL.

## 8. Centralisation des alertes dans EveBox

Après l'exécution des différents scénarios, les alertes générées par Suricata peuvent être consultées dans l'interface Web d'EveBox.

Adresse d'accès :

```text
http://192.168.32.159:5636
```

EveBox permet de consulter les événements et d'examiner les informations associées aux alertes, notamment :

- Le nom de la règle déclenchée.
- L'identifiant SID.
- L'adresse IP source.
- L'adresse IP destination.
- Le protocole concerné.
- Les informations disponibles sur l'événement.

**Vue d'ensemble des alertes dans EveBox :**

![Tableau de bord EveBox avec les alertes des tests](screenshots/evebox-overview.png)

![Tableau de bord EveBox avec les alertes des tests](screenshots/evebox-overview(1).png)

![Tableau de bord EveBox avec les alertes des tests](screenshots/evebox-DNS.png)

![Tableau de bord EveBox avec les alertes des tests](screenshots/evebox-SQLi.png)

![Tableau de bord EveBox avec les alertes des tests](screenshots/evebox-SSH.png)




Cette vue permet de retrouver dans une même interface les alertes générées pendant les différents scénarios de test.

Elle illustre le rôle complémentaire d'EveBox dans le laboratoire : faciliter la consultation et l'analyse des événements produits par Suricata.

## 9. Synthèse des tests

| Scénario | Outil utilisé | SID | Résultat |
|---|---|---|---|
| Reconnaissance réseau | Nmap | 100001 | Détection validée |
| Connexions SSH répétées | SSH | 100005 | Détection validée |
| Requête DNS longue | dig | 100006 | Détection validée |
| Énumération de répertoires Web | Gobuster | 100007 | Détection validée |
| Injection SQL | SQLmap | 100013 | Détection validée |

## 10. Limites des tests

Les tests ont été réalisés dans un environnement de laboratoire contrôlé.

Les résultats démontrent le fonctionnement des règles sur les scénarios testés, mais ne garantissent pas la détection de toutes les variantes d'une attaque.

Une alerte ne signifie pas systématiquement qu'une attaque a réussi ou qu'un système est compromis. Elle doit être analysée en tenant compte du contexte et des autres événements observés.

Par ailleurs, Suricata fonctionne ici en mode IDS : il détecte et journalise les activités, mais ne bloque pas automatiquement le trafic.

## 11. Conclusion

Ces tests ont permis de mettre en pratique plusieurs étapes du travail de détection dans un environnement SOC :

- Générer des activités réseau contrôlées.
- Observer le trafic avec Suricata.
- Écrire et tester des règles personnalisées.
- Vérifier les alertes dans les journaux `fast.log`.
- Consulter et analyser les événements avec EveBox.

Ce laboratoire constitue une première mise en pratique de la supervision réseau et de la détection d'activités suspectes à l'aide d'outils open source.

