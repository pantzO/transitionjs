# CLAUDE.md — Transition.js

Bibliothèque de présentations HTML/CSS d'Olivier Pantz (LJAD / IUT Nice). Ce fichier donne à Claude Code ce qu'il doit savoir avant de toucher au dépôt. Le guide complet est `GUIDE.md` : le lire avant toute modification du moteur ou des thèmes.

## Le principe, non négociable

- **Le moteur ne modifie jamais la structure du DOM.** `transition.js` bascule des classes, écrit des variables CSS (`--shift`, `--tj-duration`, `--current`, `--votes`…) et pose des attributs. Il n'ajoute ni ne retire aucun nœud. `poll.js` suit la même règle. Deux scripts créent des nœuds, et aucun n'est un comportement d'exécution du moteur : `tableofcontents.js` génère le HTML des sommaires (*préprocesseur* appelé avant `init`), et `graph.js` dessine à la demande de l'auteur (tracés dans le `<svg>` cible, plus un `<svg>` caché dans `body` pour la flèche des axes).
- **Tout ce qui se voit est du CSS.** Un effet se construit en CSS à partir des classes et des variables ; si une fonctionnalité semble demander du JS côté affichage, chercher d'abord une variable CSS. Exemples de ce style : le sommaire persistant (`--i` comparé à `--current`, `clamp()` comme test booléen), les barres des sondages (`width: calc(100% * var(--votes) / var(--total))`), les nombres affichés via `counter-reset: x var(--n)`.
- **Un fragment sans durée est instantané.** Les durées passent par `--tj-duration` / `--tj-delay` et la règle `[data-tj-target] { transition: all var(--tj-duration, 0s) var(--tj-delay, 0s) }` de `transition.css`. Ne jamais écrire `style.transition` en JS. Ne jamais déclarer `transition` sur `#slides` dans un thème. Exception assumée : `poll.css` fixe deux durées en dur (`width 0.6s` sur les barres, `opacity 0.4s` sur les options), car elles suivent l'arrivée des votes et non un fragment.
- **Pas d'export PDF.** Décision de principe : une présentation HTML vaut par ce qu'un PDF ne sait pas faire (vidéo, interaction, sondages). Ne pas le proposer.
- Pas de dépendance côté diapo, pas de build, pas de module : un script classique (IIFE) chargeable par `<script src>`.

## Sémantique à ne pas casser

- Une diapo = un enfant direct de `#slides` (y compris les `<h2>` de parties). `data-tj-ignore` exclut un enfant.
- `data-fragments` : `[temps] [cibles] {jetons} [durée] [délai]`. Chaque `{…}` est un fragment ; un fragment sans temps **avance le curseur**, `+n`/`-n` ne le déplacent pas, `#n` le place à n. Piège classique : deux actions au même pas dans une règle s'écrivent `[slides]{--shift++} 0.6s +0[toc]{--current++} 0.6s` — sans le `+0`, un pas de retard.
- Règles (`rules`) : un `data-fragments` en ligne gagne toujours ; entre règles, la plus spécifique (spécificité CSS ; `:not()` compte, `:where()` non) ; à égalité, la dernière. **Les règles ne se concatènent pas.** Règles par défaut : défilement (`#slides > :not(:first-child)`), `.steps > *`, `.pause`.
- Les clics sur `<a href="#id">` visant une diapo sont interceptés par le moteur (sinon le navigateur fait défiler le document par-dessus `--shift`). Le hash est mis à jour par `replaceState` : l'historique du navigateur n'est volontairement pas alimenté.
- Mode `fade` : classe `active` sur la diapo, la dernière active recouvre les précédentes. Mode `inline` : horizontal.
- Thème beamer : imite **Warsaw** (billes dans les listes, blocs colorés ; bandeau pleine largeur assumé). Numéro de page seulement avec `class="pagenumber"` sur `#slides`. Ses tailles sont absolues (4,5 vh) parce que `#slides` a `font-size: 0` — jamais de `em` sur un enfant direct de `#slides`.
- Hauteurs en `100svh` (choix d'Olivier) dans `transition.css`. `themes/sarah.css` emploie encore `100vh` (bandeau vertical des `h2`, effet de translation) : à aligner si on retouche ce thème. Une version « scène fixe 16:9 » a été prototypée mais **pas adoptée** ; le rendu en portrait sur téléphone est une question ouverte, ne pas la trancher sans lui.

## Fichiers

```
transition.js / transition.css   moteur + mise en page (colonne, inline, fade, vue d'ensemble body.navigate)
tableofcontents.js               sommaires, ids des parties, --i par entrée (à appeler avant init)
graph.js                         tracés SVG (currentColor)
poll.js / poll.css               sondages côté diapo ; server/ = serveur Node (PLMshift)
themes/base.css                  structure des sections ; layouts.css = colonnes, blocs, listes, tableaux ; beamer.css ; sarah.css (autonome)
examples/                        minimal, beamer, tour, fade, poll, newton/ (newton.tex ⇔ newton.html = la comparaison du README)
docs/compare*.png                captures beamer (Warsaw) / HTML pour le README ; doc.css pour les pages HTML du site
GUIDE.md (fr), README.md (en)    docs ; index.html = accueil du site Pages
test/run.js                      tests de logique sous jsdom ; test/screenshots.js = rendu Chromium sans écran
.gitlab-ci.yml                   site Pages : copie + pandoc README/GUIDE → readme.html/guide.html
```

Langues : commentaires de code et README en anglais ; GUIDE et échanges avec Olivier en français. Messages de commit : une ligne de résumé qui dit *quoi*, en anglais ou en français.

## Vérifier avant de livrer

```
cd test && npm install && npm test     # logique : parse, règles, spécificité, hash, pas de début
npm run screenshots                    # rend les exemples dans Chromium (test/shots/)
```

Toute modification de `transition.js`, `transition.css` ou d'un thème se vérifie **dans un navigateur**, pas seulement sous jsdom : plusieurs bugs passés (taille 0 des `h2`, défilement sur clic d'ancre, `+0` manquant dans la règle du sommaire) n'étaient visibles qu'au rendu. Pour les sondages : `cd server && POLL_KEY=secret node server.js`, puis `examples/poll.html?key=secret` d'un côté et `http://localhost:8080/s/demo` de l'autre.

`examples/newton/newton.tex` se compile avec `pdflatex` (beamer, thème Warsaw). Après une modification du `.tex` ou du thème HTML, régénérer `docs/compare*.png` (pages du PDF à 150 dpi en regard des captures HTML).

## Git et déploiement

- Dépôt de référence : PLMlab, `git@plmlab.math.cnrs.fr:pantz/transitionjs.git`, branche `main`. Un push mirror alimente automatiquement GitHub `pantzO/transitionjs` : **ne jamais pousser sur GitHub**, uniquement sur `origin`.
- Un `git push` sur `main` reconstruit le site https://pantz.pages.math.cnrs.fr/transitionjs/ (une minute). Charger les ressources depuis ce site dans d'autres pages fonctionne mal ; les cours d'Olivier passent par le miroir GitHub, via jsDelivr et sur un tag figé : `https://cdn.jsdelivr.net/gh/pantzO/transitionjs@2.1.1/transition.css`.
- **Une correction du moteur n'atteint donc pas les cours par un simple push.** Il faut (1) poser un tag annoté `vX.Y.Z` et le pousser sur `origin` (`git tag -a vX.Y.Z -m "…"`, `git push origin vX.Y.Z`) — le miroir le recopie sur GitHub et jsDelivr le sert ; (2) remplacer `@ancien` par `@nouveau` dans les pages du cours (`~/projets/R309`, dépôt GitHub `pantzO/R309`, publié sur `pantzo.github.io/R309/`), puis committer et pousser ce dépôt-là. Ne jamais déplacer un tag déjà servi par jsDelivr.
- Serveur de sondages sur PLMshift : projet `transitionjs-poll`, application `poll`, route `https://poll-transitionjs-poll.apps.math.cnrs.fr`. Un changement dans `server/` demande ensuite `oc start-build poll` ; le port 6443 de l'API est bloqué depuis le réseau de l'université (partage de connexion). Voir `server/README.md`. Ne jamais écrire la valeur de `POLL_KEY` dans un fichier du dépôt.
- `.gitignore` exclut `*.swp`, `*.patch`, `node_modules/`, les auxiliaires LaTeX. Lire `git status` avant `git add -A`. Ne pas committer `test/shots/`.
- Commits petits et cohérents, un sujet par commit ; pas de reformatage massif mêlé à un changement fonctionnel.
- Olivier est novice en Git : avant une commande non triviale (`rebase`, `reset`, `am`, résolution de conflit), expliquer ce qu'elle fait et préférer les opérations réversibles.

## Habitudes d'Olivier

- Ubuntu, Chrome, vim (d'où les `.swp`). Ses cours (R309, cryptographie) sont des decks Transition.js séparés de ce dépôt ; une régression du moteur se voit d'abord là.
- Il tient à comprendre : pour un choix technique, donner la raison et dire ce qui est un compromis.
- Pour le mode portrait / scène fixe : proposer, ne pas imposer — il a réservé son jugement.
