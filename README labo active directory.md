# Labo Active Directory

Labo personnel : un contrôleur de domaine sous **Windows Server 2025** dans VirtualBox, avec une unité d'organisation, des comptes de test et une **GPO** qui impose une politique de mots de passe.

![Gestionnaire de serveur, DC01 et labo.local](images/serveur-local.png)

## Objectif

Comprendre comment une organisation gère ses comptes et applique des règles de sécurité à tous ses utilisateurs depuis un point central.

## Environnement

| Élément | Détail |
|---|---|
| Hôte | PC portable sous Windows (16 Go de RAM) |
| Virtualisation | VirtualBox |
| Serveur | Windows Server 2025 Standard Evaluation (bureau graphique), nommé `DC01` |
| Ressources de la VM | 2 CPU, 4 Go de RAM, disque dynamique de 50 Go |
| Domaine | `labo.local` (NetBIOS : `LABO`) |
| Réseau | Accès par pont |

## Étapes réalisées

1. **Création de la VM `DC01`** et installation de Windows Server 2025 (version avec expérience utilisateur).
2. **Installation du rôle AD DS** (Services de domaine Active Directory) depuis le Gestionnaire de serveur.
3. **Promotion en contrôleur de domaine** : nouvelle forêt `labo.local`, serveur DNS et catalogue global, mot de passe DSRM.
4. **Annuaire** : création de l'unité d'organisation `Employes` et de deux comptes de test (`awa.test`, `koffi.demo`).
5. **GPO** : modification de la *Default Domain Policy* (Configuration ordinateur → Stratégies de comptes) :
   - longueur minimale du mot de passe : **12 caractères**
   - seuil de verrouillage du compte : **5 tentatives**
6. **Application** de la stratégie avec `gpupdate /force`.

![gpupdate /force](images/gpupdate.png)

## Tests et résultats

- Après `gpupdate /force`, la stratégie s'applique **sans erreur**.
- Réinitialisation du mot de passe de `awa.test` avec un mot de passe trop court : **refus** de Windows (« ce mot de passe ne correspond pas aux critères de stratégie de mot de passe »).
- Avec un mot de passe respectant la stratégie : **accepté**.

![Mot de passe refusé](images/mot-de-passe-refuse.png)

## Ce que j'ai appris

- **Active Directory** centralise les comptes et les ordinateurs d'une organisation.
- Une **OU** permet de ranger les comptes et de leur appliquer des règles différentes.
- Une **GPO** applique une règle de sécurité à tous les comptes concernés d'un seul coup.
- Un mot de passe long et un verrouillage après quelques échecs ralentissent les attaques par force brute.
- Les paramètres de mot de passe se trouvent dans la *Configuration ordinateur* de la GPO, pas dans la *Configuration utilisateur*.

## Difficultés rencontrées

- **Disque de l'hôte plein** pendant la première installation (erreur VirtualBox `VERR_DISK_FULL`) : j'ai libéré de l'espace, supprimé les partitions de la VM et recommencé l'installation.
- Raccourci Ctrl+Alt+Suppr non reçu par la VM : utilisation du menu *Entrée → Clavier → Insérer Ctrl-Alt-Suppr*.
- Mot de passe d'un utilisateur refusé à la création : il ne respectait pas la complexité exigée.

## Pistes d'amélioration

- Joindre un poste Windows client au domaine.
- Créer d'autres GPO (blocage des clés USB, restrictions sur le panneau de configuration).
- Coupler ce labo à mon mini SOC Wazuh pour surveiller le contrôleur de domaine.

## Avertissement

Tous les comptes sont **fictifs** et toutes les manipulations ont été faites **sur ma propre machine**, à des fins d'apprentissage.

---

*Keithleen EHOUI, étudiante en L3 Informatique et Réseaux de Télécommunications (spécialisation sécurité informatique), ESGIS Bénin.*
