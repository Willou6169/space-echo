# Magnéto — notes de version

## v1.1

Version actuelle : https://willou6169.github.io/space-echo/

### Ajouts
- Bouton **ENTRÉE** dans la console : coupe l'entrée audio et libère le micro. Sert à vérifier que la sortie USB fonctionne sans capture micro en cours.
- Numéro de version affiché sous le logo.

### Corrections
- **Clics et grésillements en tournant les potards** : les réglages changent maintenant en douceur, sans saut de valeur.
- **REPEAT RATE** : le changement de vitesse de bande glisse proprement, sans craquement.
- **Stabilité audio** : le moteur garde plus de marge, ce qui évite les décrochages quand l'appareil est chargé. Quelques millisecondes de latence en plus.
- **Réverb à ressort** : réponse un peu plus courte, donc moins de calcul.
- **Sortie audio sur Android** : le menu n'affiche plus deux options en double (« Système » et « Par défaut »). Il indique « Système (Android : USB automatique) », puisque c'est Android qui envoie le son vers l'USB.

## v1.0

Version d'origine : https://willou6169.github.io/space-echo/v1.0/

- Rack d'unités réorganisables (▲▼), en série ou en parallèle.
- Unité **201** : 3 têtes, sélecteur 12 modes, réverb à ressort.
- Unité **501 Chorus Echo** : têtes activables séparément, chorus stéréo, S.O.S.
- Wow/flutter, âge de bande, mode LONG, NR, panoramique et bypass sur chaque unité.
- Choix de l'entrée et de la sortie audio, vumètres, limiteur, bouton PANIQUE, mode TEST.
- Presets intégrés et presets personnels sauvegardés dans le navigateur.
