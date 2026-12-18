# La Casquette

*Anciennement Sorpresa.* En hommage au patriarche et à sa casquette en tweed.

Les cadeaux en famille, sans gâcher la surprise.

1. **Ajoute tes envies** : un titre, une précision, un lien si tu veux.
2. **Réserve ce que tu offres** dans les listes des autres. Seuls les autres le voient, jamais la personne concernée.
3. **Quand tu reçois un cadeau**, retire-le de ta liste.

L'onglet **À offrir** reprend aussi l'usage de Mes Cadeaux : tes réservations et tes propres
idées (pour n'importe qui, du groupe ou non), avec prix, « acheté » et budget, visibles par toi seule.
Un fichier exporté de Mes Cadeaux s'importe depuis ⚙︎.

## Comment c'est fait

- `index.html`, `manifest.webmanifest`, `sw.js`, `icones/` : l'appli (PWA), servie par GitHub Pages.
- `serveur/api.php` : le petit serveur, sur alwaysdata, à côté de Grazie et Corsia.
  Les données vivent hors du site, dans `~/sorpresa-data/sorpresa.sqlite`.

Le secret est tenu **par le serveur** : quand quelqu'un regarde sa propre liste,
aucune information de réservation n'est envoyée à son téléphone.
Si une envie déjà réservée est retirée, la personne qui l'avait réservée en est prévenue.
Rien ne s'efface tout seul.

## Chiffrement de bout en bout (décembre 2026)

Après l'intrusion chez l'hébergeur (15-16 décembre 2026), les groupes sont **protégés** :
le serveur ne reçoit plus que des contenus chiffrés par les téléphones, qu'il ne peut pas lire.

- **Clé du groupe** (AES-GCM 256 bits) : dans le lien d'invitation, après le `#` (`k=…`),
  partie que le navigateur n'envoie jamais au serveur. Elle chiffre le nom du groupe, les prénoms,
  les envies (titre, précision, lien) et les tirages (nom, mot).
- **Clé personnelle** : tirée (HKDF) du jeton du téléphone, que le serveur ne connaît pas.
  Elle chiffre les notes privées et le suivi des réservations (prix, acheté).
- **Ce que le serveur voit encore** : des identifiants tirés au hasard, qui possède et qui réserve quoi,
  les dates, les animaux et la taille des données chiffrées. Il applique les mêmes règles qu'avant.
- Le **lien de secours** contient aussi la clé de chaque groupe.
- Un **groupe ancien** (en clair) est protégé automatiquement quand la personne qui le gère ouvre l'appli :
  son téléphone chiffre tout ce qu'il voit et le serveur remplace tout d'un coup (action `chiffrer`).
  Chaque membre chiffre ensuite ses notes et son suivi à sa prochaine ouverture (action `proteger_prive`).
  Les autres membres doivent recevoir le nouveau lien d'invitation (l'ancien n'a pas la clé) ;
  ils retrouvent tout sans se réinscrire. Une envie déjà retirée, réservée par quelqu'un d'autre que la gestion,
  est effacée à la conversion.
- « Changer le lien » ferme la porte aux nouveaux venus mais **garde la même clé**.
- Qui perd à la fois son lien et la mémoire de son téléphone perd l'accès.

## Mise en ligne

1. Créer le dépôt `azertida/sorpresa` et y déposer tous les fichiers.
2. Activer GitHub Pages (branche `main`, dossier racine).
3. Copier `serveur/api.php` sur alwaysdata dans `www/sorpresa/api.php`.
4. L'appli appelle `https://azertida.alwaysdata.net/sorpresa/api.php`
   (constante `API_PAR_DEFAUT` dans `index.html`).
5. Ouvrir l'appli, « Créer un groupe », puis ⚙︎ → « Partager le lien ».

Le tout premier groupe se crée librement ; ensuite, seule une personne qui gère déjà
un groupe (sa clé de gestion est gardée sur son téléphone) peut en créer un autre.

## Animaux

Chacun choisit son animal (un par personne dans le groupe) : les 12 animaux aquatiques de Corsia
et 13 autres, soit 25. Images **Fluent Emoji** de Microsoft, licence MIT (`animaux/LICENCE-Fluent-Emoji.txt`).

## Plusieurs groupes

Un même téléphone peut faire partie de plusieurs groupes (famille, amies…) : on passe de l'un à l'autre
en touchant le nom du groupe, en haut. Le lien de secours les contient tous.

## Tirage au sort

La personne qui gère le groupe lance un tirage (⚙︎ → Tirage au sort) : participants, exclusions à sens unique,
un mot pour tout le monde. Le serveur tire au sort lui-même (personne ne tombe sur son propre nom, au moins trois personnes) ;
chacun découvre dans l'appli à qui il offre, et personne — gestionnaire comprise — ne voit l'ensemble des paires.
