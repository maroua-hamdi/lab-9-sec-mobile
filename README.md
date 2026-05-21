# LAB 9 : Analyse de surface d'attaque Android avec Drozer (Audit défensif)

**Auteur :** Maroua HAMDI
**Cours :** Sécurité des applications mobiles

##  Objectifs pédagogiques
Ce laboratoire a pour but de réaliser un audit de sécurité en environnement autorisé en utilisant l'outil **Drozer**. Les objectifs principaux sont :
* Maîtriser l'utilisation de Drozer pour l'analyse de sécurité d'applications Android.
* Identifier les composants Android exposés et leurs vulnérabilités potentielles.
* Évaluer les risques de sécurité liés aux composants mal configurés.
* Documenter méthodiquement les résultats d'un audit de sécurité.
* Proposer des remédiations adaptées conformes aux standards OWASP MASVS.

---

##  Étapes de Réalisation et Captures d'Écran

### Étape 1 : Configuration de l'environnement
Vérification de la présence des outils requis (`adb`, `drozer`) et de la connectivité avec l'émulateur Android.

<img width="1834" height="858" alt="pic1" src="https://github.com/user-attachments/assets/237cea6c-c6e0-460f-bf62-eb7c8aaaccd3" />


Installation de l'agent Drozer (`drozer-agent.apk`) sur l'appareil cible via ADB.

<img width="1617" height="363" alt="pic2" src="https://github.com/user-attachments/assets/379050c6-d294-458e-abc2-16e50bcc29e1" />


### Étape 2 : Connexion et validation du canal de communication
Activation du serveur embarqué (Embedded Server) sur le port `31415` depuis l'application Drozer Agent sur l'émulateur.

<img width="327" height="641" alt="pic3" src="https://github.com/user-attachments/assets/51f72e45-5494-45d3-9238-6a8a775e3f2e" />


Établissement de la connexion entre la machine hôte et l'agent via la commande `drozer console connect`. Le routage des ports ADB a été préalablement configuré.

<img width="1774" height="887" alt="pic4" src="https://github.com/user-attachments/assets/14c4bc36-99b6-4186-9197-d2230033daf9" />


### Étape 3 : Cartographie et analyse des paquets
Récupération des informations générales sur une application cible (ici `jakhar.aseem.diva`) pour analyser son UID, ses permissions requises et ses chemins d'installation.

<img width="1408" height="434" alt="pic5" src="https://github.com/user-attachments/assets/38df6014-6717-404b-9201-6217063c26e7" />

### Étape 4 : Vérification des protections et composants exposés
Analyse détaillée de la surface d'attaque d'une application vulnérable (`com.example.vulnerableapp`). Identification des composants exportés (Activities, Services, Broadcast Receivers, et Content Providers) qui pourraient être exploités par une application tierce malveillante.

<img width="850" height="580" alt="pic6" src="https://github.com/user-attachments/assets/aff1bd06-ec76-4422-9144-ac224d1f6d2e" />


### Étape 5 : Analyse des risques (Focus sur les Content Providers)
Inspection approfondie du Content Provider exposé (`.UserDataProvider`). Découverte des URIs accessibles et vérification des permissions de lecture et d'écriture, démontrant une fuite de données potentielle ou une vulnérabilité d'accès non autorisé.

<img width="850" height="346" alt="pic7" src="https://github.com/user-attachments/assets/d6175e24-5df0-4d53-85e2-f94b6cd5c7a6" />

---

##  Conclusion et Remédiations
*(Ajoutez ici vos conclusions spécifiques sur les vulnérabilités trouvées dans les composants exposés et les recommandations OWASP MASVS correspondantes, par exemple : définir `android:exported="false"`, implémenter des permissions personnalisées avec des niveaux de protection `signature`, etc.)*
