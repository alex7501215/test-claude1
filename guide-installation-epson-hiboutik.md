# Guide d'installation - Imprimante ticket de caisse Epson pour Hiboutik

## Prérequis

- Une imprimante ticket Epson compatible (TM-T20, TM-T88, TM-M30, etc.)
- Un compte Hiboutik actif
- Un ordinateur ou tablette connecté au même réseau

---

## 1. Installation physique de l'imprimante

1. **Déballez** l'imprimante et insérez le rouleau de papier thermique
2. **Connectez** l'imprimante selon votre type de connexion :
   - **USB** : Branchez le câble USB à votre ordinateur
   - **Réseau Ethernet** : Branchez le câble RJ45 à votre routeur/switch
   - **Wi-Fi** : Suivez la section Wi-Fi ci-dessous
3. **Branchez** l'alimentation et **allumez** l'imprimante

---

## 2. Installation des drivers Epson

### Windows

1. Téléchargez le driver **Epson Advanced Printer Driver (APD)** depuis :
   https://download.ebz.epson.net/dsc/search/01/search/?OSC=WS64-1
2. Installez le driver APD
3. Lancez l'utilitaire **EPSON TMNet WinConfig** (fourni avec APD) pour configurer l'IP si connexion réseau

### macOS

1. Téléchargez le driver depuis le site Epson pour votre modèle
2. Installez le package `.pkg`
3. Ajoutez l'imprimante via **Préférences Système > Imprimantes et scanners**

### Linux

```bash
# Installer les dépendances
sudo apt-get update
sudo apt-get install cups printer-driver-escpr

# Démarrer le service CUPS
sudo systemctl enable cups
sudo systemctl start cups

# Accéder à l'interface CUPS pour ajouter l'imprimante
# Ouvrir http://localhost:631 dans un navigateur
```

---

## 3. Configuration réseau de l'imprimante (si Ethernet/Wi-Fi)

### Trouver/configurer l'adresse IP

1. **Impression du ticket de configuration** : Maintenez le bouton Feed enfoncé en allumant l'imprimante pour imprimer un ticket avec les paramètres réseau actuels
2. **Via EpsonNet Config** :
   - Téléchargez EpsonNet Config depuis le site Epson
   - Lancez le logiciel, il détectera automatiquement les imprimantes sur le réseau
   - Configurez une IP fixe (recommandé) : par ex. `192.168.1.100`

### Attribuer une IP fixe (recommandé)

```
Adresse IP :      192.168.1.100  (adaptez à votre réseau)
Masque :          255.255.255.0
Passerelle :      192.168.1.1    (votre routeur)
```

> **Important** : Une IP fixe évite que l'imprimante change d'adresse après un redémarrage.

---

## 4. Configuration dans Hiboutik

### Méthode 1 : Impression via le navigateur (la plus simple)

1. Connectez-vous à votre compte **Hiboutik**
2. Allez dans **Paramètres > Point de vente > Impression**
3. Sélectionnez **"Impression navigateur"**
4. L'imprimante doit être configurée comme imprimante par défaut de votre système
5. Testez l'impression d'un ticket

### Méthode 2 : Impression directe via Hiboutik Print (recommandé)

Hiboutik propose un utilitaire **Hiboutik Print** pour l'impression directe :

1. Téléchargez **Hiboutik Print** depuis votre espace Hiboutik :
   - Allez dans **Paramètres > Point de vente > Impression**
   - Cliquez sur **"Hiboutik Print"**
   - Téléchargez la version correspondant à votre OS

2. **Installez** Hiboutik Print sur votre ordinateur

3. **Configurez** Hiboutik Print :
   - Lancez l'application
   - Sélectionnez votre imprimante Epson dans la liste
   - Configurez la largeur du papier (58mm ou 80mm selon votre modèle)
   - Testez l'impression

4. **Dans Hiboutik** (navigateur) :
   - Allez dans **Paramètres > Point de vente > Impression**
   - Sélectionnez **"Hiboutik Print"** comme méthode d'impression
   - Cliquez sur **Tester** pour vérifier que ça fonctionne

### Méthode 3 : Impression réseau directe (avancé)

Si votre imprimante est connectée en réseau :

1. Dans Hiboutik, allez dans **Paramètres > Point de vente > Impression**
2. Sélectionnez **"Impression réseau"**
3. Entrez l'adresse IP de l'imprimante (ex: `192.168.1.100`)
4. Port : `9100` (port standard pour les imprimantes Epson)
5. Testez l'impression

---

## 5. Paramètres d'impression recommandés

| Paramètre | Valeur recommandée |
|---|---|
| Largeur papier | 80mm (TM-T88/T20) ou 58mm (TM-T20II mini) |
| Encodage | UTF-8 |
| Ouverture tiroir-caisse | Activer si tiroir connecté |
| Coupure automatique | Activer |
| Logo en en-tête | Optionnel (configurable dans Hiboutik) |

---

## 6. Configuration du tiroir-caisse (optionnel)

Si un tiroir-caisse est connecté à l'imprimante via le port DK (RJ11) :

1. Dans Hiboutik : **Paramètres > Point de vente > Tiroir-caisse**
2. Activez **"Ouvrir le tiroir-caisse automatiquement"**
3. Le tiroir s'ouvrira automatiquement à chaque encaissement

---

## 7. Dépannage

### L'imprimante n'imprime pas

- Vérifiez que l'imprimante est allumée (voyant vert fixe)
- Vérifiez la connexion (USB/réseau)
- Testez avec un **self-test** : maintenez Feed en allumant l'imprimante
- Vérifiez que les drivers sont installés

### Le ticket est vide ou illisible

- Le papier est peut-être inséré à l'envers (le côté thermique doit être vers la tête d'impression)
- Grattez légèrement le papier avec l'ongle : le côté qui noircit est le côté impression

### Impression réseau ne fonctionne pas

- Vérifiez que l'ordinateur et l'imprimante sont sur le même réseau
- Testez avec un ping : `ping 192.168.1.100`
- Vérifiez que le port 9100 est accessible : `telnet 192.168.1.100 9100`
- Désactivez temporairement le pare-feu pour tester

### Hiboutik Print ne détecte pas l'imprimante

- Relancez Hiboutik Print
- Réinstallez les drivers Epson
- Essayez de redémarrer l'ordinateur

---

## 8. Modèles Epson compatibles courants

| Modèle | Connexion | Largeur papier |
|---|---|---|
| TM-T20III | USB, Ethernet | 80mm |
| TM-T88VI | USB, Ethernet, Wi-Fi | 80mm |
| TM-T88VII | USB, Ethernet, Wi-Fi | 80mm |
| TM-M30II | USB, Ethernet, Wi-Fi, Bluetooth | 80mm |
| TM-M10 | USB, Bluetooth | 58mm |
| TM-P20II | Bluetooth, Wi-Fi (portable) | 58mm |

---

## Liens utiles

- Documentation Hiboutik : https://www.hiboutik.com/aide
- Drivers Epson : https://www.epson.fr/support
- Support Hiboutik : support@hiboutik.com
