# Transition V25.2.0 → V26 — architecture et conservation des installations

**Statut : cadrage préparatoire, sans changement fonctionnel.**  
**Périmètre :** préparer la future application de bureau MaClasse et la migration d'une installation V25.2.0 sans perte des données de l'établissement.  
**Règle de livraison :** V26 ne commence qu'après la recette, la fusion et la publication de V25.2.0. Ce document ne transforme pas la PR V25.2.0 en chantier V26.

## 1. Objectif produit

V26 doit être distribuée comme **un seul logiciel MaClasse**, installable sur Windows, Fedora Linux et macOS Apple Silicon.

L'application ouvre un portail intégré proposant :
- l'ENT MaClasse existant ;
- le traitement de texte ;
- le tableur ;
- les présentations ;
- le Cloud MaClasse et les documents rattachés aux séances, devoirs et espaces partagés.

Les utilisateurs ne doivent pas installer séparément un navigateur, trois éditeurs ou un client de synchronisation. Les outils bureautiques doivent réutiliser l'identité, les comptes et les permissions MaClasse.

Le produit doit rester gratuit à utiliser et à mettre à jour, sans abonnement obligatoire ni offre LTS imposée. Les mises à jour régulières doivent être proposées depuis MaClasse. La gratuité logicielle ne signifie pas que les coûts éventuels d'hébergement, de matériel ou de signature/notarisation des applications sont nuls.

## 2. Architecture cible proposée

### 2.1 Un client Desktop et un serveur d'établissement

**Client MaClasse Desktop**
- Application Tauri 2 avec cœur Rust.
- Interface HTML/CSS/JavaScript actuelle, embarquée dans le paquet Desktop et ouverte dans la WebView de l'application.
- Couche Rust pour le transport réseau, la gestion sécurisée des sessions, les dialogues de fichiers, les téléchargements, le presse-papiers, l'impression et les fonctions système.
- Un seul portail ; l'utilisateur n'a pas à ouvrir Firefox ou Chrome.

**Serveur MaClasse**
- Conserve initialement le backend Python actuel et ses routes métier.
- Reste l'autorité centrale pour les comptes, les rôles, les permissions, les données, les fichiers et les sauvegardes.
- Fonctionne comme service supervisé sur l'ordinateur hôte de l'établissement.
- Est installé et mis à jour avec le même produit MaClasse ; l'installation d'un poste client n'a pas à héberger une seconde base de données.

**Service bureautique**
- Collabora Online CODE est le premier candidat à intégrer, sans abonnement Collabora payant dans le périmètre retenu.
- Il est hébergé une seule fois pour l'établissement sur une machine ou un environnement Linux compatible (serveur Linux, conteneur ou VM selon l'hôte).
- MaClasse conserve le stockage, les droits et les relations documentaires ; Collabora fournit les moteurs Writer, Calc et Impress.
- L'intégration WOPI (ou une interface équivalente documentée) devra être validée avant de figer le choix du moteur.
- L'actualisation du moteur bureautique est un composant distinct, piloté depuis l'écran de mises à jour MaClasse.

Le même installateur MaClasse pourra proposer la configuration « ordinateur hôte » ou « poste client ». Seul l'hôte exécute le service central. Tous les postes utilisent le même portail Desktop.

### 2.2 Pourquoi ne pas réécrire immédiatement le serveur en Rust

Le passage à une application native ne nécessite pas de réécrire tous les modules métier. Le serveur Python existant possède déjà les règles métier, les contrôles d'accès, les sauvegardes et les routes utilisées par l'ENT.

Le premier objectif est de remplacer le navigateur comme conteneur d'interface, pas de réécrire la logique de l'ENT. Une migration progressive de fonctions serveur vers Rust pourra être décidée plus tard, uniquement si elle apporte un bénéfice démontré.

## 3. État technique constaté dans le candidat V25.2.0

Constat effectué sur la branche `fix/v25.1.2-cross-module-consistency` avant l'ajout de ce document.

### 3.1 La séparation données / programme existe déjà

Dans `server.py` :
- `ROOT` désigne actuellement le dossier du programme ;
- `DATA_DIR` utilise `MACLASSE_DATA_DIR` lorsqu'il est défini, sinon `ROOT/data` ;
- la base principale est `DATA_DIR/maclasse.json` ;
- les téléversements sont dans `DATA_DIR/uploads` ;
- les sauvegardes, certificats TLS, journaux, états de mise à jour et états de lecture des nouveautés utilisent également le dossier de données.

Cette séparation est le principal point d'appui de la migration. Le chemin des données doit devenir indépendant du chemin du nouvel exécutable Desktop/Serveur.

Références : [server.py — configuration des chemins](../server.py#L20-L32), [server.py — gestion des chemins et des sessions](../server.py#L2320-L2415).

### 3.2 Le serveur sert encore l'interface web

Le backend utilise actuellement `SimpleHTTPRequestHandler` et le navigateur reçoit notamment `index.html`, `_all.js`, `release_notes.js` et `class_tracking.js`.

V26 devra embarquer les ressources de l'interface dans le paquet Desktop. Le service central ne sera plus obligé de fournir l'interface à chaque client Desktop, mais il conservera temporairement le service web pour la compatibilité V25 et une solution de secours pendant la transition.

### 3.3 Le frontend est encore fortement couplé au navigateur

Dans `_all.js`, les points de dépendance identifiés comprennent :
- les appels réseau `fetch()` vers les routes `/api/...` ;
- les sessions par cookies HTTP ;
- les téléchargements construits avec `Blob`, `URL.createObjectURL` et des liens temporaires ;
- les sélections et téléversements de fichiers ;
- le presse-papiers ;
- les fenêtres d'impression et `window.open()` ;
- les préférences locales via `localStorage` ;
- certains états de navigation dans `location.search` et `history.replaceState`.

Les usages DOM, CSS et Web APIs de rendu peuvent rester dans la WebView. Les fonctions qui dépendent du navigateur doivent passer progressivement par une couche d'adaptation commune.

Références : [_all.js — transport API](../_all.js#L25-L40), [_all.js — connexion](../_all.js#L350-L375), [_all.js — préférences et exports](../_all.js#L1930-L1975), [_all.js — impressions](../_all.js#L2230-L2240).

### 3.4 Le contrôle d'origine réseau doit être traité explicitement

Le serveur vérifie actuellement le couple `Host` / `Origin` et attend une origine web qui corresponde exactement à l'adresse et au schéma du serveur. Les sessions sont stockées côté serveur et identifiées par un cookie `HttpOnly; SameSite=Strict`.

Une interface servie depuis l'origine interne de Tauri ne peut pas simplement continuer à faire les mêmes appels `fetch('/api/...')` : son origine n'est plus celle du serveur. Il ne faut surtout pas résoudre ce problème avec un CORS `*`, une désactivation de TLS ou une exception de certificat.

**Orientation recommandée :** centraliser les requêtes dans un transport Desktop contrôlé par Rust. Ce transport contacte le serveur HTTPS, applique les contrôles de certificat, conserve le cookie de session dans un magasin mémoire dédié et transmet les en-têtes attendus par le serveur. Le frontend reçoit une réponse normalisée par l'adaptateur. Le mode navigateur V25 continue d'utiliser son transport web actuel.

Cette approche permet de conserver provisoirement le protocole et les routes du backend, sans ouvrir l'API à des origines arbitraires. La gestion des certificats privés de l'établissement devra être intégrée à l'assistant de connexion ; aucun contournement TLS ne sera accepté.

Référence : [server.py — contrôle Host/Origin et cookie de session](../server.py#L2330-L2410).

## 4. Stratégie de migration des données V25.2.0

### 4.1 Principe non négociable

**V26 doit reprendre les données V25.2.0 ; il ne doit pas créer un nouvel établissement vide ni demander une réimportation manuelle.**

La migration initiale ne doit pas modifier le modèle métier ou réécrire `maclasse.json` sans nécessité. Le premier démarrage V26 doit lire la même base et les mêmes pièces jointes.

### 4.2 Détection du dossier existant

Lors de la migration, l'installateur doit :
1. détecter l'installation V25 et son service actif ;
2. lire le `MACLASSE_DATA_DIR` réellement utilisé par le service, s'il est configuré ;
3. sinon reprendre le chemin historique `<dossier-V25>/data` ;
4. vérifier la présence et la lisibilité de la base, des téléversements et des certificats ;
5. mémoriser le chemin de données retenu dans la configuration du service V26.

Le nouveau `APP_ROOT` (fichiers du programme) et le `DATA_DIR` (données persistantes) doivent être deux chemins explicitement distincts. Le démarrage V26 ne doit jamais recalculer le dossier de données à partir du nouvel emplacement de l'exécutable.

### 4.3 Sauvegarde et bascule

Avant toute bascule :
- arrêter proprement le service V25 ;
- vérifier qu'aucun autre serveur n'utilise la base ;
- produire une sauvegarde complète hors du dossier de programme ;
- conserver la base, les pièces jointes, les sauvegardes existantes, la configuration TLS et les paramètres de l'établissement ;
- enregistrer un inventaire et des empreintes des fichiers copiés si une relocalisation est nécessaire.

La solution la moins risquée pour la première transition est de **conserver le dossier de données existant à son emplacement exact**, en transmettant explicitement son chemin au nouveau service. Si le déplacement vers un emplacement système standard est finalement nécessaire, il devra être une opération séparée, avec copie préparatoire, vérification, bascule atomique et conservation de l'ancienne source jusqu'à validation complète.

L'ancien dossier V25 ne doit jamais être supprimé tant qu'il contient le seul exemplaire des données.

### 4.4 Retour arrière

En cas d'échec du démarrage, d'échec de santé ou d'incompatibilité :
- arrêter le service V26 ;
- rétablir l'ancien exécutable et son lanceur/service V25 ;
- rétablir le chemin de données précédent ;
- restaurer la sauvegarde uniquement si la base a effectivement été modifiée et que le retour arrière le nécessite ;
- vérifier que les comptes et les fichiers sont de nouveau accessibles.

La possibilité de revenir à V25 doit être conçue avant la publication V26, pas ajoutée après un incident.

### 4.5 Schéma et migrations métier

La première livraison Desktop devrait rester compatible avec le schéma de données existant de V25.2.0 autant que possible. Si un changement est inévitable, il doit être :
- versionné ;
- sauvegardé avant application ;
- idempotent et interrompable sans corruption ;
- accompagné d'une stratégie de compatibilité et de retour arrière ;
- exécuté uniquement par le serveur central, jamais par chaque poste client.

## 5. Travaux de préparation à effectuer dans la branche V25

Ces travaux ne doivent pas être introduits dans la PR de livraison V25.2.0 tant que la recette utilisateur est en cours. Ils seront réalisés sur une campagne préparatoire dédiée après stabilisation de V25.2.0, avant les fonctionnalités visibles de V26.

### P0 — rendre le frontend transport-agnostique
- Introduire un seul adaptateur réseau, utilisé par tous les appels API et téléversements.
- Préserver exactement le transport navigateur existant par défaut.
- Prévoir une implémentation Desktop Rust distincte sans exposer de secrets dans JavaScript.
- Maintenir les réponses, statuts HTTP et en-têtes nécessaires à la synchronisation et au contrôle de révision.

### P0 — isoler les fonctions de plateforme
- Centraliser le presse-papiers, les téléchargements, la sélection de fichiers, l'ouverture de pièces jointes et l'impression.
- Garder des implémentations web fonctionnelles pour V25.
- Prévoir les implémentations natives correspondantes pour Tauri.
- Conserver les préférences non sensibles de l'interface par appareil ; ne jamais y stocker les mots de passe ou les secrets de session.

### P0 — séparer explicitement les chemins
- Distinguer `APP_ROOT`, `DATA_DIR` et, si nécessaire, le cache de mise à jour.
- Faire en sorte que le chemin de données soit fourni explicitement au service et non déduit du dossier de l'application.
- Documenter tous les répertoires persistants nécessaires au démarrage et à la restauration.

### P1 — préparer le contrat de communication
- Formaliser les routes et formats de réponses utilisés par le frontend.
- Ajouter une information de compatibilité de protocole à l'endpoint de santé, de façon additive.
- Prévoir une négociation de capacités entre client Desktop et serveur.
- Garder les contrôles d'origine, d'authentification, de rôle et de périmètre côté serveur.

### P1 — préparer la construction et l'installation
- Créer le projet Tauri/Rust dans un répertoire indépendant du frontend V25.
- Définir les builds GitHub Actions par plateforme : Windows x64, Fedora Linux x86_64 et macOS Apple Silicon.
- Prévoir un paquet client commun et un mode d'installation hôte qui configure le service central.
- Évaluer un empaquetage autonome du backend Python (par exemple via PyInstaller, construit sur chaque système cible) ; ne pas supposer qu'un binaire produit sur macOS fonctionne sur Windows ou Linux.
- Préparer la signature et le mécanisme de mise à jour de l'application Desktop, sans confondre cette mise à jour avec celle du serveur ou de Collabora.

## 6. Mises à jour gratuites et régulières

L'interface MaClasse doit proposer une rubrique unique de mises à jour, mais les composants peuvent être publiés séparément :

1. **Client Desktop** : mise à jour signée du programme installé sur les postes.
2. **Serveur MaClasse** : sauvegarde, maintenance, arrêt propre, mise à jour du service et redémarrage contrôlé.
3. **Collabora CODE** : mise à jour du service bureautique hébergé sur le serveur, avec contrôle de compatibilité et retour arrière de l'image/configuration.

Les versions stable et bêta seront distribuées par des canaux distincts. Les mises à jour ne doivent jamais écraser `DATA_DIR`. Le serveur doit communiquer la plage de versions client/protocole acceptée.

Aucun abonnement de mise à jour ne doit être nécessaire. Les composants retenus doivent avoir une voie d'installation et de mise à jour communautaire gratuite documentée. Les coûts éventuels de domaine, d'hébergement, de matériel, de certificats de signature ou de service Apple restent des coûts d'infrastructure/distribution, pas des abonnements au logiciel MaClasse.

## 7. Organisation Git après publication de V25.2.0

Une fois V25.2.0 publiée :
- `main` : versions stables publiées uniquement ;
- `beta` : intégration de la prochaine génération ;
- branches temporaires courtes : une fonctionnalité ou un correctif précis, fusionnés dans `beta`, puis supprimés ;
- tags et releases : conservés pour toutes les versions livrées.

La branche `beta` doit être créée depuis le commit exact de `main` après publication V25.2.0. Elle ne doit pas être créée depuis la branche de PR avant fusion.

Les anciennes branches encore porteuses de commits doivent être auditées avant suppression. Une PR fermée sans fusion n'est pas une preuve que sa branche ne contient rien d'utile.

## 8. Ordre de livraison

1. Terminer la recette utilisateur de V25.2.0 sur une copie isolée.
2. Corriger les écarts confirmés et relancer la CI de la tête exacte.
3. Fusionner V25.2.0, valider `main`, publier la release signée et vérifier la mise à jour sur la copie.
4. Créer `beta` depuis `main` publié et actualiser la politique de branches.
5. Implémenter les préparations P0 de transport, plateforme et chemins.
6. Construire le premier client MaClasse Desktop avec l'ENT existant, sans Collabora dans cette toute première étape.
7. Installer le serveur V26 en réutilisant les données V25.2.0, puis valider le retour arrière.
8. Intégrer Collabora CODE au Cloud et aux modules pédagogiques.
9. Ajouter les mises à jour intégrées des trois composants.
10. Publier V26 seulement lorsque le scénario de migration V25.2.0 → V26 est répétable et documenté.

## 9. Hors périmètre immédiat

Tant que V25.2.0 n'est pas publiée :
- ne pas commencer les fonctionnalités visibles de V26 ;
- ne pas modifier le schéma de données pour anticiper la bureautique ;
- ne pas déplacer les données de l'établissement ;
- ne pas supprimer le service web V25 ;
- ne pas installer Collabora sur la machine de production ;
- ne pas fusionner de code Rust/Tauri dans la branche stable.

Ce cadrage prépare la migration sans fragiliser la version que l'établissement est en train de valider.
