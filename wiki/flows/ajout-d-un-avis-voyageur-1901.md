---
title: Ajouter un avis voyageur, et les six endroits qu’il touche
type: flow
status: active
sources:
  - src/index.src.html
  - scripts/check-content.js
  - llms.txt
created: 2026-12-18
updated: 2026-12-18
---

# Ajouter un avis voyageur, et les six endroits qu’il touche

Les avis viennent d’Airbnb, cités sans lien : la réservation passe par Cocoonr
([[reservation-vers-cocoonr-1901]]). Le texte des avis se charge en JavaScript chez Airbnb et ne
se lit pas depuis le conteneur : Florian les colle. La note et le nombre d’avis, eux, se lisent sur
la page de l’annonce (« Évaluation de X sur 5 sur la base de N commentaires »).

## Ce qu’un avis neuf touche

1. **La diapositive** du carrousel `#avis` de `src/index.src.html`, en tête : le plus récent
   d’abord. Les clés `reviews.rN*` suivent l’ordre d’affichage, donc ajouter en tête renumérote
   toutes les autres (`rNQuote`, `rNNote`, `rNSource`, `slideN`, `id="reviewNoteN"`).
2. **Les quatre dictionnaires** : `rNQuote` (texte d’origine, identique partout), `rNNote`,
   `rNSource`, et les libellés `slideN` « Avis N sur M », dont le total M change pour tous.
3. **`rNNote`** suit la forme « provenance : texte cité ». Le script du carrousel coupe au premier
   deux-points pour faire de la provenance un surtitre. Dans la langue de l’avis, la note dit
   « Avis rédigé en … » et n’est jamais affichée.
4. **Le JSON-LD** : un nœud `Review` dans `review`, avec `inLanguage`.
5. **L’`AggregateRating`** : `ratingValue` et `reviewCount` reprennent la note Airbnb, pas la
   moyenne des avis affichés. Tous les avis n’ont pas de texte : le site en montre moins que
   `reviewCount`.
6. **`llms.txt`** répète la note et le nombre d’avis ; `npm run check` échoue s’ils divergent du
   JSON-LD ([[visibilite-dans-les-assistants-ia-1901]]).

La note s’écrit avec deux décimales (4,89), comme Airbnb, même quand Florian l’arrondit en parlant.

## Pièges

- **Un avis qui commence en cours de phrase.** L’avis de Julia (décembre 2026) commence par
  « Sinon » : la première partie n’est pas publique. Il est cité à partir de la suite, marquée
  « […] ». Les fautes du voyageur sont gardées telles quelles.
- **Le build dans un clone superficiel** redate les quarante articles : voir
  [[chaine-de-generation-1901]]. Désapprofondir le clone avant `npm run build`.

## Sources

- `src/index.src.html`, section `#avis`, dictionnaires `translations` et nœud `VacationRental`
- `scripts/check-content.js`, `checkLlms`
