# Publier MorseLab sur Google Play

## 0. Avant tout (une seule fois)

1. **Clé de signature** : `C:\Users\cedri\MorseLab-cles\` contient `morselab-upload.jks` et `keystore.properties` (mot de passe).
   **Copie ce dossier dans un endroit sûr** (clé USB + gestionnaire de mots de passe). Sans elle, tu ne pourras plus envoyer de mise à jour
   (Google peut la réinitialiser, mais c'est long). Elle n'est jamais envoyée sur GitHub (`.gitignore`).
2. **SQL** : colle `supabase/schema.sql` en entier dans Supabase › SQL Editor › Run (ajoute `delete_my_account` et `delete_account_with_code`).
3. **GitHub Pages** : sur github.com › dépôt MorseLab › Settings › Pages › Source : *Deploy from a branch* › Branch : `main`, dossier `/docs` › Save.
   Après 1 à 2 minutes, vérifie :
   - https://cedricbrodeur-creator.github.io/MorseLab/privacy.html
   - https://cedricbrodeur-creator.github.io/MorseLab/delete.html

## 1. Construire le fichier à envoyer

```
npx cap sync android
cd android
JAVA_HOME="C:/Program Files/Android/Android Studio/jbr" ./gradlew bundleRelease
```
Fichier : `android/app/build/outputs/bundle/release/app-release.aab` (copie : `MorseLab-<version>.aab` à la racine).
**À chaque mise à jour**, augmente `versionCode` (1, 2, 3…) et `versionName` dans `android/app/build.gradle`.

## 2. Play Console › Créer une application

- Nom : MorseLab · Langue par défaut : Français (Canada) · Application · Gratuite.

## 3. Configurer l'application (tableau de bord)

| Section | Réponse |
|---|---|
| Politique de confidentialité | https://cedricbrodeur-creator.github.io/MorseLab/privacy.html |
| Accès à l'application | Toutes les fonctionnalités sont accessibles sans identifiants |
| Annonces | Non, l'app ne contient pas d'annonces |
| Classification du contenu | Catégorie « Toutes les autres applications » (Référence / Éducation). Violence, sexe, langage, drogues : non. **Interaction entre utilisateurs : oui** (messages entre amis ajoutés par code). Partage de position : non. Achats numériques : non. |
| Public cible | 13 ans et plus (13-15, 16-17, 18+). Ne coche pas les moins de 13 ans : sinon il faut suivre le programme Familles. |
| Application d'actualités | Non |
| Applications de santé | Non |
| Applications gouvernementales / financières | Non |
| Suppression de compte | URL : https://cedricbrodeur-creator.github.io/MorseLab/delete.html |

### Sécurité des données (Data safety)

- L'app collecte ou partage des données : **Oui**
- Chiffrées en transit : **Oui** · Les utilisateurs peuvent demander la suppression : **Oui**
- Création de compte : **Oui, nom d'utilisateur et autre authentification** (compte anonyme + code de récupération)

| Type de données | Collecté | Partagé | Facultatif | Finalité |
|---|---|---|---|---|
| Infos personnelles › Nom (pseudo choisi) | Oui | Non | Oui | Fonctionnement de l'app, gestion du compte |
| Infos personnelles › ID utilisateur | Oui | Non | Oui | Fonctionnement de l'app, gestion du compte |
| Messages › Autres messages intégrés (bouteilles) | Oui | Non | Oui | Fonctionnement de l'app |
| Activité dans l'app › Autres actions (progression, scores) | Oui | Non | Oui | Fonctionnement de l'app |

**Ne pas déclarer** : Audio (le micro est analysé sur l'appareil, jamais transmis : Google n'exige pas de déclarer ce qui ne quitte pas le téléphone),
position, contacts, e-mail, identifiants publicitaires.
« Partagé » = Non : Supabase agit comme sous-traitant (hébergement), ce n'est pas un partage au sens de Google.

### Fiche du store (Croissance › Présence sur le Store › Fiche principale)

Textes : `store/fiche.md`. Images : `store/fr|en|es/`.
Ajoute les traductions anglais et espagnol avec « Gérer les traductions » et leurs propres images.
- Catégorie : **Éducation** · Tags : Éducation, Langues, Radio
- Coordonnées : e-mail obligatoire (affiché publiquement ; un e-mail dédié est conseillé)

## 4. Test fermé obligatoire (compte personnel créé après novembre 2023)

1. Tests › Test fermé › Créer une version › Envoie `app-release.aab`.
2. Testeurs : une liste d'au moins **12 adresses Gmail** (amis, famille, groupes de radioamateurs, r/morsecode, r/amateurradio, Discord).
3. Envoie-leur le lien d'inscription : ils doivent **s'inscrire puis garder l'app installée 14 jours d'affilée**.
4. Après 14 jours avec au moins 12 testeurs : Tableau de bord › **Demander l'accès à la production** (questionnaire sur le test).
5. Production › Créer une version › même `.aab` (ou une version plus récente) › Lancement.

Le premier examen prend généralement de quelques jours à une semaine.

## 5. À chaque mise à jour

- `versionCode` +1 dans `android/app/build.gradle`
- bumper le cache de `www/sw.js`
- `npx cap sync android`, puis `bundleRelease`, puis envoyer le `.aab`
- si de nouvelles données sont collectées (publicité, analyses…), mettre à jour `docs/privacy.html` et la section Sécurité des données **avant**.
