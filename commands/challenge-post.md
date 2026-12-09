---
description: Retrouve un post NIIS 2027 dans Canva grâce à son identifiant (ex. #recr03) et le challenge directement.
argument-hint: "#recr03 | CAI-01 | STI-02 | POL-01"
---

Challenge le post dont l'identifiant est : $ARGUMENTS

Utilise le skill `niis-challenge-comm`.

1. **Lire l'identifiant.** Il commence par `#recr` (Recrutement), `#spon` (Sponsors) ou `#sens` (Sensibilisation), suivi d'un numéro. Ce peut aussi être un code de format (`CAI-01`, `STI-02`, `POL-01`…) : dans ce cas, cherche ce code dans les designs de campagne. Si aucun identifiant n'est donné ou s'il ne correspond à aucun de ces formats, demande-le avant de continuer.
2. **Retrouver le post dans Canva.** Avec le connecteur Canva, ouvre le design de la campagne correspondante :
   - `#recr` → « Posts recrutement étudiant NIIS2027 »
   - `#spon` → « Posts sponsors/partenaires NIIS2027 »
   - `#sens` → « Posts sensibilisation NIIS2027 »
   Cherche la ou les pages qui portent exactement cet identifiant (dans le titre ou le texte de la page ; un carrousel peut en avoir plusieurs). S'il n'y est pas, cherche aussi dans « Posts généraux NIIS2027 ». S'il reste introuvable, dis-le et demande le lien Canva, sans challenger un autre post à la place.
3. **Confirmer en une ligne** le design et les pages trouvés, puis enchaîner sans attendre.
4. **Challenger directement** avec les étapes 2, 4 et 5 de la méthode du skill : fiche de la campagne, posts précédents (identifiants de numéro inférieur dans le même design), grille commune et points propres à la campagne, verdict et version corrigée. Si la légende n'est pas dans le design, challenge le visuel et demande la légende à la fin.

Repère aussi le code de format s'il y en a un (`CAI`/`CAL` carrousel, `STI`/`STL` story, `POI`/`POL` post classique ; `I` = Instagram, `L` = LinkedIn) et adapte le challenge au format, comme décrit dans le skill.
