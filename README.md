# Android Dialog Personnalisé - Exemple Simple

Projet simple pour démontrer l'utilisation de dialogs personnalisés en Android Java.

## Package
`tn.isitcom.gueddes.dialogexample`

## Fonctionnalités

- **Dialog simple** : Dialog personnalisé avec titre, message et boutons
- **Dialog avec formulaire** : Dialog avec des champs de saisie (nom et email)

## Concepts Expliqués

### 1. Création d'un Dialog Personnalisé
- Utilisation de la classe `Dialog`
- `requestWindowFeature(Window.FEATURE_NO_TITLE)` pour masquer la barre de titre
- `setContentView()` pour définir le layout personnalisé

### 2. Layouts XML
- `dialog_custom_simple.xml` : Layout pour le dialog simple
- `dialog_custom_form.xml` : Layout pour le dialog avec formulaire

### 3. Gestion des Événements
- `OnClickListener` sur les boutons
- Méthode `dismiss()` pour fermer le dialog

### 4. Récupération des Données
- `findViewById()` pour accéder aux composants
- `getText().toString().trim()` pour récupérer le texte des EditText

## Structure du Code

Tout le code est dans `MainActivity.java` avec deux méthodes principales :
- `showSimpleDialog()` : Affiche un dialog basique avec titre, message et boutons
- `showFormDialog()` : Affiche un dialog avec formulaire de saisie

## Utilisation

L'application contient deux boutons :
1. **Dialog Simple** : Ouvre un dialog avec un message et deux boutons (OK/Annuler)
2. **Dialog avec Formulaire** : Ouvre un dialog permettant de saisir un nom et un email

## Compilation

- **Minimum SDK** : 21 (Android 5.0)
- **Target SDK** : 34 (Android 14)
- **Langage** : Java

## Auteur
ISITCOM - Projet pédagogique