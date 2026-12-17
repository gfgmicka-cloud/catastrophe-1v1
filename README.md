# 🌋 Survie Catastrophe — 1 contre 1

Jeu en ligne 2 joueurs : construis ton abri en **60 secondes**, puis survis à la catastrophe !

## Comment jouer

**Vue première personne par défaut** (bouton 👁️ ou touche `V` pour basculer en 3e personne) :
tu te déplaces dans ta parcelle, tu sautes, et tu vis la catastrophe depuis ton abri.

- **Desktop** : `ZQSD` / flèches pour bouger, souris pour regarder (clic pour capturer,
  `Échap` pour libérer), `Espace` sauter, **clic gauche** poser le bloc visé,
  **clic droit** ou `F` effacer, `1`/`2`/`3` ou molette pour bois/pierre/béton.
- **Mobile/tablette** : joystick **dynamique** (il apparaît sous ton pouce gauche,
  poussé à fond = **course**), glisser à droite pour regarder (sensibilité réglable
  dans le menu), gros boutons **POSER** (maintenir = poser en continu) / **SAUT** /
  **EFFACER**, tout en multi-touch simultané. Bouton plein écran dans le menu.
- ⚠️ Ta **vie dépend de l'endroit où tu te tiens** à la fin de la construction :
  mets-toi **dans** ton abri, sous le toit ! Dehors ou sur le toit, tu prends cher.
  Tu peux monter sur tes blocs en sautant, mais pas quitter ta parcelle.
  Ton adversaire te voit bouger et sauter en direct (et toi aussi).

- **🌐 En ligne 1 contre 1** : crée un salon, envoie le code (5 lettres) ou le lien
  d'invitation (`?room=XXXXX`) à ton adversaire. La partie démarre automatiquement
  dès qu'il rejoint. Vous voyez vos abris se construire en direct.
- **🤖 Solo contre l'IA** : affronte Robot Brico, qui construit son propre abri.

## Déroulement (3 manches)

1. **⚠️ Prévision** : l'alerte annonce la catastrophe à venir.
2. **🏗️ Construction (60 s)** : pose des blocs sur ta parcelle (7×7, jusqu'à 5 de haut)
   autour de ton personnage, avec un budget de **130 🪙**.
   - 🪵 **Bois** : 4 🪙, résistance 35 — pas cher, parfait pour un toit.
   - 🪨 **Pierre** : 8 🪙, résistance 80 — solide et équilibrée.
   - 🧱 **Béton** : 14 🪙, résistance 150 — ultra-résistant mais cher.
   - ⛏️ Effacer rembourse les blocs (ceux qui perdent leur soutien tombent aussi).
3. **💥 Catastrophe (~12 s)** : tsunami 🌊, tornade 🌪️, séisme 🫨, pluie de
   météores ☄️ ou **éruption volcanique 🌋** (le volcan en arrière-plan explose :
   bombes volcaniques, coulée de lave au sol, pluie de cendres — **le bois brûle !**).
   3 catastrophes sont tirées parmi les 5, sans répétition. Les blocs encaissent, s'effondrent, et ton personnage perd de la
   vie selon sa protection (murs + toit, matériaux, côté exposé…).
4. **📊 Score de manche** = vie restante (❤️ 0–100) + 2 points par bloc survivant.

Le total des 3 manches désigne le vainqueur. Revanche possible immédiatement.

### Conseils de survie

- 🌊 **Tsunami** : la vague vient de l'océan (fond de l'île) — murs hauts et
  solides côté mer, ils absorbent la vague pour les blocs derrière.
- 🌪️ **Tornade** : murs tout autour **et** toit, sinon tu t'envoles.
- 🫨 **Séisme** : le bois souple encaisse mieux ; évite le béton lourd en hauteur.
- ☄️ **Météores** : le toit est vital, béton ou pierre au-dessus de ta tête.
- 🌋 **Éruption** : pas de bois (il prend feu et propage l'incendie) — murs et
  toit en pierre/béton, et la hauteur te protège de la coulée de lave au sol.

## Technique

- Fichier unique `index.html`, aucun build. Three.js 0.170 (modules ES, importmap
  jsDelivr épinglé), bloom Unreal, ACES, ombres, qualité graphique adaptative
  (mobile/tablette allégés), sons synthétisés WebAudio.
- En ligne : Supabase Realtime (présence + broadcast), supabase-js `@2`.
  L'hôte génère la graine et la séquence de catastrophes ; les phases sont
  pilotées par des horodatages partagés (rattrapage complet si un onglet passe en
  arrière-plan) ; les poses de blocs et les positions des joueurs sont diffusées en direct, la grille finale + la position du joueur sont échangées et les dégâts
  sont calculés de façon **déterministe** (même graine + mêmes grilles =
  mêmes résultats des deux côtés).
- `?test=1` : mode test discret (phases raccourcies), `?disaster=tsunami|tornado|quake|meteor|volcano`
  force la catastrophe. Marqueur de version : `DESIGN_VERSION = "catastrophe-v1.2"`.
