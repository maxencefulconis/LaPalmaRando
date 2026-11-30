LA PALMA RANDO — Application iPhone (PWA)
==========================================

CONTENU
- index.html            : l'app complète (carte HD, GPS, itinéraires, fiche étapes) — tout est inclus, aucun serveur requis
- manifest.webmanifest   : déclaration de l'app (nom, icône, plein écran)
- sw.js                  : service worker = fonctionne 100 % hors-ligne après le 1er chargement
- icon-180/192/512.png   : icônes de l'écran d'accueil

INSTALLATION EN 5 MINUTES (gratuit, sans compte pour tester)
------------------------------------------------------------
1. Sur un ordinateur : dézippez ce dossier.
2. Ouvrez https://app.netlify.com/drop dans le navigateur.
3. Glissez-déposez le DÉZIPPE (le dossier contenant index.html) sur la page.
   -> Netlify vous donne une adresse HTTPS du type https://votre-nom.netlify.app
4. Sur l'iPhone : ouvrez cette adresse dans Safari.
5. Bouton Partager (carré avec flèche) -> « Sur l'écran d'accueil » -> Ajouter.

C'EST TOUT. L'app s'ouvre maintenant comme une vraie application :
- plein écran, sans barre Safari ;
- fonctionne hors-ligne (mode avion OK) grâce au service worker ;
- GPS AUTORISÉ car l'adresse est en HTTPS (contrairement à un fichier local) ;
- l'icône « La Palma » apparaît comme une app native.

NOTES
- Alternative à Netlify Drop : GitHub Pages (créer un repo, uploader les fichiers,
  Settings -> Pages). Toute URL HTTPS convient.
- Pour mettre à jour l'app après une modification : redéposez le dossier sur
  Netlify ; l'iPhone récupérera la nouvelle version au prochain lancement.
- Si Netlify vous attribue un nom aléatoire, vous pouvez le changer gratuitement
  dans les paramètres du site.
