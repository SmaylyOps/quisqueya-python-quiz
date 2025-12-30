#  Quisqueya Quiz Système

Quisqueya Quiz Système est une application de quiz interactive en **ligne de commande (CLI)** développée en **Python**.
Elle est disponible à la fois sous forme de **script Python (.py)** et d’**application exécutable Windows (.exe)** générée avec **PyInstaller**.

L’application permet de tester ses connaissances à l’aide de questions chronométrées, avec gestion des scores, classement des joueurs et révision détaillée des réponses.

---

## 🚀 Fonctionnalités

*  Questions chronométrées avec passage automatique
*  Réponse par **numéro ou texte** (accents ignorés)
*  Deux modes de jeu :

  * Mode rapide (questions aléatoires)
  * Mode par thème
*  Sauvegarde automatique des scores
*  Classement des meilleurs joueurs
*  Statistiques par joueur
*  Révision complète des questions après chaque partie
*  Application exécutable **Windows (.exe)**

---

## 🛠️ Technologies utilisées

* **Python 3**
* Modules standards :

  * `json`, `os`, `time`, `random`, `threading`, `dataclasses`
* Stockage des données en **JSON**
* **PyInstaller** pour la génération du fichier `.exe`

---

## 📂 Structure du projet

```
quisqueya-quiz/
│
├── quisqueya_quiz_système.py   # Code source Python
├── quisqueya_quiz_système.exe  # Application exécutable (Windows)
├── questions/                  # Banque de questions (JSON)
├── scores.json                 # Fichier des scores
└── README.md                   # Documentation
```

---

## ▶️ Utilisation

###  Option 1 : Lancer avec Python

**Prérequis :** Python 3 installé

```bash
python quisqueya_quiz_single.py
```

---

###  Option 2 : Lancer l’application Windows (.exe)

1. Double-clique sur `quisqueya_quiz.exe`
2. Aucune installation de Python n’est nécessaire

---

##  Format des questions (JSON)

Exemple :

```json
[
  {
    "id": 1,
    "theme": "Culture générale",
    "niveau": "Facile",
    "texte": "Quelle est la capitale d’Haïti ?",
    "options": ["Cap-Haïtien", "Port-au-Prince", "Gonaïves"],
    "bonne_option": 1
  }
]
```

---

##  Scores & Classement

* Les scores sont enregistrés automatiquement
* Consultation du classement depuis le menu principal
* Filtrage possible par thème

---

##  Auteurs
```
* **Smayly Chrislend DUMEZIL**
  Étudiant en **Génie Électrique**
  Code étudiant : **DU216309**

* **Jorguinio MARCELIN**
  Étudiant en **Génie Informatique**
  Code étudiant : **MA245905**
```
---

##  Objectif du projet
```
Projet 7 : Application Console “Quiz Python” (boucles + OOP) 
Objectif : Construire un jeu éducatif en console. 
Exigences : 
● Classe Question (texte, options, réponse correcte). 
● Interface console : 
        ○ poser 10 questions 
        ○ compter le score final 
● Mélanger les questions avant la partie. 
● Sauvegarder les scores dans un fichier. 
Ce projet a été réalisé dans un but **pédagogique**, afin de :
```
```
## Nous avons pu apprendre à :
* renforcer la maîtrise du langage Python
* travailler avec des fichiers JSON
* gérer le temps et les entrées utilisateur
* concevoir une application CLI complète
* créer une application exécutable Windows
```
---

##  Licence

Projet libre d’utilisation à des fins **éducatives et personnelles**.

---

 *Bon jeu et bonne découverte de Quisqueya Quiz Système !*
