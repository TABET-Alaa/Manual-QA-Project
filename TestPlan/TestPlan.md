# Test Plan — OrangeHRM Demo

**Produit** : OrangeHRM (instance de démo)  
**Version testée** : OS 5.x (démo publique)  
**Date** : 2025-10-09  
**Rédigé par** : QA Manual -TABET Alaaddine-

## 1. Objectifs
- Vérifier les principaux flux RH: **Login**, **PIM (Employee Management)**, **Leave**, **Admin**.
- Évaluer la stabilité de l'instance démo et la qualité des validations UI/serveur.

## 2. Portée (Scope)
### Inclus
- Authentification (login/logout, erreurs)
- PIM: ajouter / rechercher un employé
- Leave: appliquer un congé, vérifier l’affichage dans My Leave / Leave List
- Admin: gestion basique d’utilisateurs/Job Titles si accessible

### Exclus
- Performance, sécurité avancée,emailing
- Scénarios payants/avancés non disponibles sur la démo

## 3. Stratégie de test
- **Type**: Fonctionnel, UI, Usabilité
- **Niveaux**: Système (boîte noire)
- **Technique**: Test basé sur les exigences (exploratoire en complément)
- **Données**: jeu de données minimal (1–3 employés de test)

## 4. Environnement
- URL: https://opensource-demo.orangehrmlive.com/
- Navigateur: Chrome 
- OS: Windows 10
- Crédentials (démo): Admin / admin123 
- Résolution écran: ≥ 1366×768

## 5. Rôles et responsabilités
- **Test Lead/QA**: planification, revue, reporting
- **QA**: design/exécution des cas de test, création des bugs

## 6. Risques
- Instabilité de l’instance publique (reset, données partagées)
- Données concurrentes (d’autres utilisateurs manipulent la démo)
- Changements UI non annoncés

## 7. Critères d’entrée / sortie
- **Entrée**: accès valide, modules visibles, cas de test prêts
- **Sortie**: 0 blocking bug, 0 critical ouvert, rapport final publié

## 8. Planification (haute niveau)
- Design cas de test: J0–J1
- Exécution & bug tracking: J1–J2
- Rapport final & publication GitHub: J2


# Analyse des exigences & Portée — OrangeHRM Demo

## Sources
- Exploration de l’UI de la démo
- Aide en ligne OrangeHRM (modules PIM, Leave, Admin)

## Modules principaux
- **Login/Dashboard**
- **PIM (Employee Management)** : ajout d’un employé, recherche, édition
- **Leave** : appliquer un congé, consulter My Leave / Leave List
- **Admin** : (si accessible) création utilisateur, rôles simples

## Hypothèses
- L’instance se **réinitialise régulièrement**.
- Les permissions **Admin** permettent d’accéder à PIM/Leave.
- Les intitulés/menus peuvent **varier** légèrement selon la version
