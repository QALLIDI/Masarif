# Publier مصاريفي sur Google Play — guide pas à pas

Ce qui est déjà prêt dans le projet :
- App en **Android 16 (API 36)**, affichage bord à bord et bouton retour prédictif.
- Identifiant Play : **`ma.qallidi.masarif`**, version **2.1** (code 12).
- GitHub construit automatiquement l'**AAB signé** (`masarif-play.aab`) dès que les secrets sont configurés.
- Politique de confidentialité : `docs/privacy.html` (publiée via GitHub Pages).
- Fiche Play complète : `play/` (textes, icône, bannière, captures).

---

## Étape 1 — Secrets GitHub (5 min)
1. Ouvre le dossier `signing/` (sur ton PC, **jamais sur GitHub**) et lis `LISEZ-MOI-SECRETS.txt`.
2. Sur github.com/QALLIDI/Masarif → **Settings → Secrets and variables → Actions → New repository secret**, crée les 4 secrets indiqués.
3. **Sauvegarde le dossier `signing/`** (clé USB / Drive privé).

## Étape 2 — Pousser le projet
```
git add -A
git commit -m "v2.1 : préparation Google Play"
git push
```
Dans **Actions**, le build doit être vert. Dans **Releases**, tu trouves `masarif-play.aab` (pour Play) et `masarif.apk` (signé, pour tester).

## Étape 3 — Politique de confidentialité en ligne
GitHub → **Settings → Pages** → Source : *Deploy from a branch* → Branch **main**, dossier **/docs** → Save.
Après 1–2 minutes, l'URL est : **https://qallidi.github.io/Masarif/privacy.html**
⚠️ Le dépôt doit être **public** pour GitHub Pages gratuit.

## Étape 4 — Compte Google Play Console
1. https://play.google.com/console → créer un compte **personnel** (25 $, une seule fois).
2. Vérification d'identité (pièce d'identité) + vérification d'un téléphone Android.

## Étape 5 — Créer l'app dans la Console
**Créer une application** → Nom : `مصاريفي - تتبع المصاريف` · Langue par défaut : **Arabe** · Application · Gratuite.

Puis remplis **« Configurer votre application »** :

| Section | Réponse |
|---|---|
| Règles de confidentialité | `https://qallidi.github.io/Masarif/privacy.html` |
| Accès à l'application | Toutes les fonctionnalités sont accessibles sans restriction |
| Annonces | **Non**, l'app ne contient pas d'annonces |
| Classification du contenu | Catégorie *Utilitaire / Productivité* → répondre **Non** à toutes les questions (violence, jeux d'argent, etc.) |
| Public cible | **18 ans et plus** (évite les règles « Familles ») |
| Application d'actualités | Non |
| Applications de santé | Aucune |
| Fonctionnalités financières | **Aucune des fonctionnalités listées** (l'app ne fait ni paiement, ni prêt, ni investissement : c'est un carnet de dépenses) |
| Sécurité des données | Voir ci-dessous |
| Applications gouvernementales | Non |

**Sécurité des données (Data safety)**
- Votre application collecte-t-elle ou partage-t-elle des types de données requis ? → **Non**
- (Les données restent sur l'appareil ; la sauvegarde Android vers le compte Google de l'utilisateur n'est pas considérée comme une collecte par le développeur.)
- Les données sont-elles chiffrées en transit ? → *non applicable (aucune transmission)*
- Les utilisateurs peuvent-ils demander la suppression ? → Oui (désinstallation / effacer les données)

**Fiche principale du Store** : copier les textes et images du dossier `play/` (voir `play/fiche-google-play.md`). Ajouter la traduction **Français** si tu veux.

## Étape 6 — Test fermé (obligatoire pour un nouveau compte personnel)
1. **Tests → Tests fermés → Créer un canal** (ex. « Famille »).
2. Ajoute une **liste de testeurs** : au moins **12 adresses Gmail** (vise 15–20 pour être tranquille).
3. **Créer une version** → importe `masarif-play.aab` → accepte **la signature d'application par Google Play** → Notes : « الإصدار الأول ».
4. Envoie le **lien d'inscription** aux testeurs : chacun clique sur « Devenir testeur » puis installe l'app depuis Play.
5. Ils doivent **rester inscrits 14 jours d'affilée** et ouvrir l'app de temps en temps.

## Étape 7 — Production
Après 14 jours : **Tableau de bord → Demander l'accès à la production**, réponds au questionnaire (comment s'est passé le test, ce que tu as corrigé). Validation habituelle : quelques jours. Ensuite, **Production → Créer une version** avec le même AAB (ou un plus récent).

## Mettre à jour l'app ensuite
1. Augmente `versionCode` (+1) et `versionName` dans `app/build.gradle`.
2. `git push` → nouvel AAB dans Releases → l'importer dans la Console.

---

### ⚠️ Important pour tes données actuelles
L'app Play a un nouvel identifiant (`ma.qallidi.masarif`) et une autre signature : elle **ne remplace pas** l'APK de test installé aujourd'hui, c'est une app séparée.
Avant de passer à la version Play : dans l'ancienne app → ⚙️ → **حفظ نسخة**, puis dans la nouvelle → **استرجاع نسخة**.
