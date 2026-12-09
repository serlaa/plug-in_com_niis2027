---
description: Va chercher le dernier post créé dans les designs Canva NIIS 2027 et le challenge avec la stratégie de communication.
argument-hint: "[optionnel : campagne, titre de page ou lien Canva]"
---

Challenge le dernier post créé par l'utilisateur, avec le skill `niis-challenge-comm`.

Précisions éventuelles de l'utilisateur : $ARGUMENTS

1. **Trouver le dernier post.** Avec le connecteur Canva, cherche les designs NIIS 2027 triés du plus récent au plus ancien modifié :
   - « Posts recrutement étudiant NIIS2027 » → campagne Recrutement
   - « Posts sponsors/partenaires NIIS2027 » → campagne Sponsors
   - « Posts sensibilisation NIIS2027 » → campagne Sensibilisation
   - « Posts généraux NIIS2027 » → post général, hors campagne
   Prends le design modifié le plus récemment et lis-le. Le dernier post est celui qui porte l'identifiant de numéro le plus élevé (`#recr`, `#spon` ou `#sens` suivi d'un numéro, ex. `#sens04`) ; sans identifiant, prends la dernière page (ou le dernier groupe de pages s'il s'agit d'un carrousel). Si l'utilisateur a donné un lien, une campagne ou un titre de page ci-dessus, utilise-le à la place.
2. **Confirmer en une ligne.** Dis quel design, quel identifiant et quelle(s) page(s) tu vas challenger, et la campagne correspondante. Si tu as un doute sur la page, demande avant de continuer.
3. **Demander la légende** si elle n'est pas dans le design (le texte du post Instagram ou LinkedIn), et le réseau s'il n'est pas évident.
4. **Challenger** en suivant les étapes 2, 4 et 5 de la méthode du skill `niis-challenge-comm` : lire la fiche de la campagne et les posts précédents du même design, passer la grille commune et les points propres à la campagne, puis rendre le verdict et une version corrigée.

Repère aussi le code de format s'il y en a un (`CAI`/`CAL` carrousel, `STI`/`STL` story, `POI`/`POL` post classique ; `I` = Instagram, `L` = LinkedIn) et adapte le challenge au format, comme décrit dans le skill.
