# Documentation pour le Wiki GitHub

## **Présentation**
Ce projet consiste en un script Python permettant d'effectuer un traceroute vers une URL ou une adresse IP donnée. Il affiche la liste des adresses IP des différents sauts du chemin réseau, avec la possibilité d'afficher les résultats au fur et à mesure ou de les enregistrer dans un fichier.

Ce script a été développé dans le cadre du TP6 de réseau.

---

## **Fonctionnalités SMART**

### **1. Traceroute vers une URL ou une adresse IP**
- **Objectif** : Fournir la liste des adresses IP des différents sauts réseau jusqu'à la destination spécifiée.
- **Entrée** : Une URL ou une adresse IP.
- **Sortie** : Liste des adresses IP des sauts réseau affichée dans la console.

### **2. Affichage progressif des résultats**
- **Objectif** : Afficher chaque adresse IP au fur et à mesure qu'elle est découverte.
- **Option** : `-p` ou `--progressive`.

### **3. Enregistrement des résultats dans un fichier**
- **Objectif** : Enregistrer la liste des adresses IP dans un fichier texte.
- **Option** : `-o` ou `--output-file` suivi du chemin du fichier de sortie.

### **4. Compatibilité multiplateforme**
- **Objectif** : Assurer le bon fonctionnement sur Windows, Linux et macOS.
- **Détail** : Le script détecte automatiquement le système d'exploitation et utilise la commande appropriée (`traceroute` ou `tracert`).

---

## **Commandes d'utilisation**

### **Commande de base**
```bash
python traceroute.py <URL ou adresse IP>
```

### **Avec l'option `-p` pour l'affichage progressif**
```bash
python traceroute.py <URL ou adresse IP> -p
```

### **Avec l'option `-o` pour l'enregistrement dans un fichier**
```bash
python traceroute.py <URL ou adresse IP> -o <nom_du_fichier>
```

### **Avec les options combinées**
```bash
python traceroute.py <URL ou adresse IP> -p -o <nom_du_fichier>
```

---

## **Exemple d'exécution**
Voici un exemple d'exécution de la commande avec les options combinées :
```bash
python traceroute.py www.google.com -p -o resultats_traceroute.txt
```

Le script affiche les résultats au fur et à mesure et les enregistre dans le fichier `resultats_traceroute.txt`.

---

## **Rapport sur l'utilisation des outils d'IA**

### **Outils utilisés**
- **ChatGPT** :
  - Génération initiale du code et assistance pour la structure du script.
  - Proposition des options d'affichage progressif et d'enregistrement des résultats.
  - Aide pour la rédaction de la documentation.

### **Expérience avec l'IA**
- **Points positifs** :
  - Gain de temps considérable pour la rédaction du code.
  - Aide efficace dans la gestion des spécificités multiplateformes (Windows, Linux, macOS).
  - Assistance précieuse pour structurer la documentation de manière claire et concise.

- **Points négatifs** :
  - Quelques ajustements manuels ont été nécessaires pour adapter le script aux exigences spécifiques de l'exercice.
  - Le temps d'exécution sous Windows est légèrement plus long avec `tracert`.

---

## **Conclusion**
Ce projet a permis de développer un script utile et flexible pour effectuer des traceroutes en ligne de commande. Le script est compatible avec les principaux systèmes d'exploitation et peut être utilisé dans divers contextes de troubleshooting réseau.

Pour toute question ou suggestion, veuillez consulter le dépôt GitHub ou contacter le développeur via la page du projet.

