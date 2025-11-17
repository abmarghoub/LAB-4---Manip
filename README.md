# LAB 4 - Manipulation Dynamique des Fragments avec FragmentManager et FragmentTransaction

### Réalisé par

**Abla MARGHOUB**

### Encadré par

**Pr. Mohamed LACHGAR**

### Module

**Techniques de Programmation Avancée**

### Établissement

**École Normale Supérieure - Université Cadi Ayyad**

---


## 1. Objectif du TP

* Créer et utiliser des **fragments dynamiques** dans une activité.
* Naviguer entre plusieurs fragments à l’aide du **FragmentManager**.
* Gérer les événements dans les fragments (boutons, SeekBar, etc.).
* Comprendre et observer le **cycle de vie d’un fragment**.
* Sauvegarder et restaurer l’état d’un fragment (rotation, navigation…).

---

## 2. Description des interfaces et classes

| Fichier / Fragment / Classe | Type                | Rôle                                                                                        |
| --------------------------- | ------------------- | ------------------------------------------------------------------------------------------- |
| **MainActivity.java**       | Activité principale | Contient les boutons de navigation et gère l'affichage des fragments dans le `FrameLayout`. |
| **activity_main.xml**       | Layout              | Interface principale composée de boutons et d’un conteneur de fragments.                    |
| **FragmentOne.java**        | Fragment            | Affiche un texte avec bouton qui change dynamiquement ce texte.                                |
| **fragment_one.xml**        | Layout Fragment     | Interface simple avec TextView et Button.                                                   |
| **FragmentTwo.java**        | Fragment            | Contient un SeekBar avec TextView affichant la valeur en temps réel.                           |
| **fragment_two.xml**        | Layout Fragment     | Interface avec SeekBar et TextView.                                                         |

---

##  3. Fonctionnement global

1. L'application démarre et affiche automatiquement **FragmentOne**.

<img width="485" height="822" alt="Capture d&#39;écran 2025-11-17 104353" src="https://github.com/user-attachments/assets/72e88bc5-23aa-4414-8451-d98165614c4d" />

2. Deux boutons dans l'activité permettent de changer de fragment :

   * **Fragment 1** : affiche un texte modifié lorsqu’on appuie sur un bouton.
     
   <img width="487" height="843" alt="f2" src="https://github.com/user-attachments/assets/1bbfc665-a8b3-451c-8260-5429d4dd413b" />

   * **Fragment 2** : SeekBar dont la valeur change dynamiquement.
  
    <img width="396" height="837" alt="f12" src="https://github.com/user-attachments/assets/04fcbb61-45ab-40d2-a14e-4f2f722974b1" />


---

##  4. Architecture technique

### 4.1 Stack technologique

| Élément          | Technologie                            |
| ---------------- | -------------------------------------- |
| Langage          | **Java**                               |
| Framework mobile | **Android SDK**                        |
| UI               | **XML Layouts et Fragments**            |
| Min SDK          | **24+**                                |
| Architecture     | Activity + Fragments + FragmentManager |

---

### 4.2 Structure du projet

<img width="477" height="790" alt="image" src="https://github.com/user-attachments/assets/ca6c6936-35a2-494f-927d-74899a9aa831" />


---
## 5. Démostration

https://github.com/user-attachments/assets/baf257a8-2f5d-4915-8fae-44ac8b7646ad

---
