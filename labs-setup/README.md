
# Installation et configuration de Suricata

## 1. Présentation

Cette étape consiste à installer et configurer **Suricata** sur un système Linux afin de surveiller le trafic réseau et de détecter des activités potentiellement suspectes.

Dans ce laboratoire, Suricata est utilisé en mode **IDS (Intrusion Detection System)**. Il analyse le trafic réseau et génère des alertes lorsqu'une règle de détection correspond à une activité observée.

> **Documentation officielle :** [https://suricata.io/](https://suricata.io/)
>
> **Guide officiel d'installation et de configuration :** [https://docs.suricata.io/](https://docs.suricata.io/)

## 2. Installation sur Linux

Les commandes ci-dessous concernent les distributions Linux basées sur Debian, notamment Debian et Ubuntu.

### Mise à jour du système

```bash
sudo apt update
sudo apt upgrade -y
```

### Installation de Suricata

```bash
sudo apt install -y suricata suricata-update
```

- `suricata` : installe le moteur de détection réseau.
- `suricata-update` : permet de télécharger et de mettre à jour les règles de détection.

### Vérification de l'installation

```bash
suricata --build-info
```

Cette commande permet de vérifier la version installée et les fonctionnalités disponibles.

Pour consulter l'état du service :

```bash
sudo systemctl status suricata
```

Le service peut nécessiter une configuration de l'interface réseau avant son démarrage.

## 3. Configuration de Suricata

Le fichier principal de configuration est :

```bash
/etc/suricata/suricata.yaml
```

Pour l'ouvrir :

```bash
sudo nano /etc/suricata/suricata.yaml
```

Ce fichier permet notamment de définir l'interface réseau à surveiller, le réseau interne à protéger et les paramètres de fonctionnement de Suricata.

### 3.1. Choix de l'interface réseau

Avant de modifier la configuration, il faut identifier l'interface réseau utilisée par la machine :

```bash
ip -br addr
```

Dans ce laboratoire, l'interface utilisée est `ens33`.

Dans la section `af-packet` du fichier `suricata.yaml`, il faut donc renseigner cette interface :

```yaml
af-packet:
  - interface: ens33
```
![Choix de l'interface](Screenshot/Mini-SOC-Suricata-Lab-Conf(ens33).png)
**Pourquoi ?**

Suricata doit savoir sur quelle interface réseau écouter afin d'analyser les paquets qui y circulent. Le nom de l'interface doit correspondre à celui réellement présent sur la machine.

### 3.2. Définition du réseau à surveiller : HOME_NET

La variable `HOME_NET` permet de définir le réseau considéré comme interne et à protéger.

Exemple :

```yaml
HOME_NET: "[192.168.32.0/24]"
```
![Choix de l'interface](Screenshot/Mini-SOC-Suricata-Lab-Conf.png)

Cette valeur est un exemple correspondant au réseau utilisé dans le laboratoire. Elle doit être adaptée à l'adressage réel de chaque environnement.

**Pourquoi ?**

Cette variable permet aux règles de Suricata de distinguer le réseau interne des réseaux externes. Elle est notamment utilisée par les règles qui ciblent les systèmes appartenant à `$HOME_NET`.

### 3.3. Fonctionnement en mode IDS

Dans ce laboratoire, Suricata est utilisé en mode **IDS (détection passive)**.

Dans ce mode, Suricata observe et analyse le trafic réseau afin de détecter les activités correspondant aux règles configurées. Il génère des événements et des alertes, mais ne bloque pas automatiquement les connexions.

Ce choix permet de commencer par observer le comportement du réseau et de vérifier les détections sans intervenir sur le trafic.

> Le mode IPS, qui permet notamment de bloquer du trafic lorsqu'il est configuré correctement, n'est pas activé dans cette première version du laboratoire.

## 4. Vérification de la configuration

Après les modifications, il est important de vérifier que le fichier de configuration ne contient pas d'erreur.

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Cette commande lance un test de configuration sans démarrer la surveillance réseau.

Si le test est concluant, le service peut être activé et démarré :

```bash
sudo systemctl enable --now suricata
```

Vérifier ensuite son état :

```bash
sudo systemctl status suricata
```

Les journaux de Suricata sont disponibles dans :

```bash
/var/log/suricata/
```

Le fichier `eve.json` contient notamment les événements générés par Suricata. Il sera utilisé par EveBox pour afficher et analyser les alertes.

## 5. Pourquoi utiliser SQLite avec EveBox ?

EveBox permet de consulter les événements produits par Suricata à travers une interface Web.

Pour ce laboratoire, **SQLite** a été choisi comme moteur de stockage.

Ce choix est principalement lié aux ressources matérielles limitées de l'environnement.

Contrairement à une architecture reposant sur Elasticsearch, SQLite ne nécessite pas le déploiement d'un serveur de base de données distinct. Il utilise un fichier local pour stocker les données.

Les avantages pour ce laboratoire sont :

- Une installation et une configuration plus simples.
- Une consommation de ressources adaptée à un environnement léger.
- Aucun serveur Elasticsearch supplémentaire à administrer.
- Un stockage local suffisant pour les besoins de ce laboratoire.

SQLite présente toutefois des limites pour les environnements volumineux ou fortement sollicités. Pour un SOC à plus grande échelle, un moteur de stockage plus adapté peut être nécessaire.

**Important :** le choix de SQLite se fait dans la configuration d'EveBox, et non dans le fichier `suricata.yaml`.

## 6. Résultat attendu

À la fin de cette étape :

- Suricata est installé sur le système Linux.
- L'interface réseau à surveiller est définie.
- Le réseau interne est renseigné dans `HOME_NET`.
- Suricata fonctionne en mode IDS.
- Le fichier de configuration est validé.
- Le service Suricata est opérationnel.

La prochaine étape consiste à configurer EveBox afin de centraliser et visualiser les événements générés par Suricata.

