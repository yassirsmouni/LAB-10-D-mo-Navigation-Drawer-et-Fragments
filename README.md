# 📱 Navigation Drawer avec Fragments – Application Android

## 🎯 Objectif
Le but de ce TP est de créer une application Android utilisant un **Navigation Drawer** pour naviguer entre plusieurs **Fragments**.

---

## 📚 Concepts étudiés
- Navigation Drawer  
- DrawerLayout  
- NavigationView  
- Fragment  
- FragmentTransaction  
- ListFragment  
- Menu items  

---

## 📁 Structure du projet
- MainActivity.java  
- BlankFragment.java  
- BlankFragment2.java  
- FragmentList.java  
- activity_main_drawer.xml  
- content_main.xml  
- fragment_blank.xml  
- fragment_blank2.xml  

---

## 🛠️ Étapes de réalisation

### 1️⃣ Création du projet
Le projet a été créé avec Android Studio en utilisant le template **Navigation Drawer Activity** :
- Langage : Java  
- Min SDK : 24  

---

### 2️⃣ Modification du menu
Le menu du Navigation Drawer a été modifié dans `activity_main_drawer.xml` avec trois éléments :
- Fragment 1  
- Fragment 2  
- Fragment List  

---

### 3️⃣ Création des fragments
Deux fragments simples ont été créés :
- Fragment 1 → fond rose  
- Fragment 2 → fond bleu  

---

### 4️⃣ Création du conteneur
Un `FrameLayout` nommé `contenu` a été ajouté dans `content_main.xml` pour afficher les fragments dynamiquement.

---

### 5️⃣ Gestion des clics du menu
La méthode `onNavigationItemSelected()` permet de détecter l’élément sélectionné et de remplacer le fragment affiché.

---

### 6️⃣ Ajout de la liste
`FragmentList` hérite de `ListFragment` et affiche une liste de 10 éléments via un `ArrayAdapter`.

---

### 7️⃣ Test de l’application
- Fragment 1 → fond rose  
- Fragment 2 → fond bleu  
- Fragment List → liste d’éléments  
<img width="410" height="639" alt="image" src="https://github.com/user-attachments/assets/9075ecf1-73e0-4f2e-ab59-5aa14b1af262" />

---

## ✅ Conclusion
Ce TP montre comment utiliser un **Navigation Drawer** pour naviguer entre plusieurs fragments dans une application Android.
