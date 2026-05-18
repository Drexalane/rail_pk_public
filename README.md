# Rail PK

Overlay Android affichant la position sur le réseau ferroviaire en temps réel, sur toutes les lignes françaises.

PK superposé au-dessus de toute application (PDF, navigation…). Usage en cabine de conduite.

## Téléchargement

APK dans les [Releases](https://github.com/Drexalane/rail_pk_public/releases).

## Installation

Télécharger l'APK, autoriser les sources inconnues, installer. Au premier lancement, accepter les permissions (affichage par-dessus, localisation, batterie).

## Utilisation

1. Lancer **Rail PK** → page de garde avec :
   - **Démarrer** → la fenêtre apparaît, reste au premier plan
   - **Alerte survitesse** → activer/désactiver + régler le seuil (VL −3 / VL / VL +3)
   - **Couleur du PK** → 7 couleurs (magenta, rouge, orange, jaune, vert, bleu, noir)
   - **Centrer** → replace la fenêtre en bas
   - **README** → documentation intégrée
2. La fenêtre affiche :
   - **PK** en grand (arrondi à 200 m)
   - **Code ligne** (ex: 570000)
   - **Ø** vitesse moyenne de marche (arrêts exclus), **Σ** distance parcourue
   - **Alerte survitesse** → le seuil surveillé dès qu'il est calculable, « désarmée » sinon, dans la même couleur que le code ligne
   - Perte GPS : PK grisé (plus de symbole)
3. Déplacer la fenêtre (glisser-déposer)

## Alerte de survitesse

Disponible **sur l'axe à grande vitesse Paris-Lyon-Marseille** uniquement, là où la vitesse limite de chaque tronçon est vérifiée. Ailleurs, l'alerte reste inactive. Les vitesses surveillées sont les marches normales (fond de ligne et fortes pentes).

**Activer/désactiver et régler : page de garde (mémorisé).** Le HUD affiche alors le **seuil surveillé** (par exemple 273) dès qu'il est calculable, même sans GPS ; sinon « Alerte survitesse DÉSARMÉE ». Couleur fixe, la même que le code ligne, l'odomètre et la vitesse moyenne.

- **Réglage** (par défaut **VL**) : **VL −3 km/h**, **VL**, ou **VL +3 km/h** — la vitesse d'alerte se déplace autour de la limite.
- **Anticipation fixe** : **+10 km/h** de 1 km à 500 m avant une zone plus lente, **+5 km/h** dans les 500 derniers mètres, puis la vitesse réglée une fois dans la zone. Chaque seuil doit être tenu 2 secondes.
- Le signal est **sonore seul**, en continu pendant le dépassement, et s'arrête dès le retour sous le seuil.
- L'alerte est **activée par défaut** à l'installation.

Limites : le sens de circulation est déduit du cap GPS, et si la position ne tombe pas sur l'axe, l'alerte se tait. **Sans GPS (tunnel, perte de signal), l'alerte ne sonne pas** : elle se coupe 2,5 s après la perte et ne se déclenche jamais sur la vitesse extrapolée. En banalisation, la vitesse réelle peut être plus basse que celle de la table, et l'alerte se tait aussi. Le GPS est moins précis que les instruments de bord : c'est un garde-fou, pas une mesure.

## FAQ

- **PK gelé** → vitesse < 3 km/h, normal. Reprend au-dessus.
- **Pas de GPS** → attendre le fix (10-30 s).
- **PK grisé** → perte GPS ou position extrapolée (tunnel). Recalage automatique.
- **La fenêtre disparaît** → désactiver l'optimisation batterie pour Rail PK.

## Vie privée

Aucune donnée collectée. GPS local uniquement. Aucune connexion Internet. 100 % offline.

## Avertissement

Le PK affiché et l'alerte de survitesse sont des aides, elles ne remplacent pas l'instrumentation réglementaire.

## Retour utilisateur

Ouvrir une [Issue](https://github.com/Drexalane/rail_pk_public/issues) (compte GitHub gratuit requis).

## Licence

Tous droits réservés — Copyright (c) 2026 Alexandre DIDIER. Usage personnel uniquement. Toute reproduction, modification, redistribution ou utilisation commerciale est interdite sans autorisation écrite de l'auteur.
