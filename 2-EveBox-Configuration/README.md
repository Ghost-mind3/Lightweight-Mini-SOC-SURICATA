
# Installation et configuration d'EveBox

## 1. Présentation

[EveBox](https://evebox.org/) est un outil qui permet de consulter et d'analyser les événements générés par Suricata à travers une interface Web.

Dans ce laboratoire, EveBox est utilisé pour visualiser les alertes enregistrées par Suricata dans le fichier `eve.json`.

Il facilite la consultation des événements et permet d'identifier plus facilement les activités suspectes détectées sur le réseau.

## 2. Environnement utilisé

| Élément | Configuration |
|---|---|
| Système | Debian |
| Outil | EveBox |
| Fichier de configuration | `/etc/evebox/evebox.yaml` |
| Répertoire de données | `/var/lib/evebox` |
| Journal Suricata | `/var/log/suricata/eve.json` |
| Port Web | `5636` |
| Base de données | SQLite |

## 3. Installation d'EveBox

### 3.1. Préparation du système

Mettre à jour la liste des paquets et installer `curl` :

```bash
sudo apt update
sudo apt install curl -y
```

### 3.2. Ajout du dépôt officiel

Télécharger la clé du dépôt EveBox :

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://evebox.org/files/evebox.asc -o /etc/apt/keyrings/evebox.asc
```

Ajouter le dépôt officiel :

```bash
echo "deb [signed-by=/etc/apt/keyrings/evebox.asc] https://evebox.org/files/debian stable main" | sudo tee /etc/apt/sources.list.d/evebox.list
```

Actualiser la liste des paquets :

```bash
sudo apt update
```

### 3.3. Installation

Installer EveBox :

```bash
sudo apt install evebox -y
```

Vérifier la présence du service :

```bash
sudo systemctl status evebox
```

Documentation officielle : [https://evebox.org/](https://evebox.org/)

## 4. Configuration d'EveBox

Le fichier principal de configuration est :

```bash
sudo nano /etc/evebox/evebox.yaml
```

Il permet de définir les paramètres de fonctionnement d'EveBox, notamment l'adresse d'écoute, le port Web, le stockage et la source des événements.

Dans ce laboratoire, les paramètres suivants ont été retenus :

- **Adresse d'écoute :** `0.0.0.0`
- **Port Web :** `5636`
- **TLS :** désactivé
- **Authentification :** désactivée
- **Base de données :** SQLite
- **Répertoire de données :** `/var/lib/evebox`

![Configuration d'EveBox](screenshots/evebox-configuration.png)

### 4.1. Pourquoi choisir SQLite ?

EveBox peut utiliser différents moteurs de stockage, notamment SQLite et Elasticsearch.

Pour ce laboratoire, SQLite a été choisi afin de limiter la consommation de ressources matérielles.

Ce choix présente plusieurs avantages :

- Stockage local dans un fichier.
- Pas besoin de déployer un serveur Elasticsearch supplémentaire.
- Configuration et administration plus simples.
- Adapté aux besoins d'un laboratoire de petite taille.

Elasticsearch peut être intéressant dans des environnements plus importants nécessitant des capacités de recherche et d'indexation avancées. Cependant, il demande davantage de ressources.

SQLite représente donc un choix cohérent pour conserver une architecture légère.

## 5. Connexion avec Suricata

Suricata enregistre les événements réseau dans différents fichiers de journalisation.

Le fichier utilisé dans ce laboratoire est :

```text
/var/log/suricata/eve.json
```

EveBox doit pouvoir lire ce fichier pour afficher les événements et les alertes.

La configuration d'EveBox doit donc référencer le journal EVE de Suricata.

### 5.1. Vérification des droits d'accès

Le service EveBox utilise l'utilisateur système `evebox`.

Vérifier que cet utilisateur peut lire le fichier :

```bash
sudo -u evebox test -r /var/log/suricata/eve.json && echo "Lecture EVE OK"
```

Résultat attendu :

```text
Lecture EVE OK
```

Cette vérification permet de confirmer que les permissions nécessaires sont en place.

## 6. Démarrage et vérification du service

Activer le démarrage automatique d'EveBox :

```bash
sudo systemctl enable evebox
```

Redémarrer le service pour appliquer la configuration :

```bash
sudo systemctl restart evebox
```

Vérifier son état :

```bash
sudo systemctl status evebox
```

Le service doit apparaître avec l'état :

```text
active (running)
```

## 7. Accès à l'interface Web

EveBox utilise le port `5636` pour son interface Web.

Depuis le serveur, l'interface est accessible à l'adresse :

```text
http://127.0.0.1:5636
```

Depuis une autre machine du réseau, utiliser l'adresse IP du serveur :

```text
http://192.168.32.159:5636
```

L'interface permet de consulter les événements générés par Suricata, de visualiser les alertes et d'examiner les informations associées au trafic détecté.

![Interface Web d'EveBox](screenshot/evebox-dashboard.png)

## 8. Résultat obtenu

À la fin de cette étape :

- EveBox est installé sur le serveur Debian.
- Le service est actif et configuré pour démarrer automatiquement.
- SQLite est utilisé pour le stockage des données.
- EveBox peut lire le fichier `eve.json` de Suricata.
- L'interface Web est accessible sur le port `5636`.
- Les événements et alertes générés par Suricata peuvent être consultés.

## 9. Limites de la configuration

Cette configuration est destinée à un laboratoire local.

L'authentification et le chiffrement TLS sont désactivés afin de simplifier les tests dans le réseau isolé.

Pour un déploiement dans un environnement réel, il faudrait notamment sécuriser l'accès à l'interface Web et adapter les paramètres de stockage aux volumes d'événements attendus.


