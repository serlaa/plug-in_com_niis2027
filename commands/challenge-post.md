---
description: Retrouve un post NIIS 2027 dans Canva grâce à sa campagne et son code (ex. #sens CAI-01) et le challenge directement.
argument-hint: "#sens CAI-01 | #recr ST-02 | #spon PO-01"
---

Challenge le post : $ARGUMENTS

Utilise le skill `niis-challenge-comm` (voir sa partie « Identifiants des posts »).

1. **Lire la demande.** Elle contient une campagne (`#recr`, `#spon` ou `#sens`) et un code de post (`CAI-01`, `CAL-01` pour un carrousel, `ST-01` pour une story, `PO-01` pour un post classique). S'il manque la campagne ou le code, demande-le avant de continuer.
2. **Retrouver le post dans Canva.** Avec le connecteur Canva, ouvre le design de la campagne :
   - `#recr` → « Posts recrutement étudiant NIIS2027 »
   - `#spon` → « Posts sponsors/partenaires NIIS2027 »
   - `#sens` → « Posts sensibilisation NIIS2027 »
   Pour un carrousel, récupère toutes les pages nommées `CODE-NN-…` (ex. `CAI-01-1`, `CAI-01-2`…), dans l'ordre de leur dernier numéro : ensemble, elles forment le post. Pour une story ou un post classique, prends la page nommée par le code (ex. `ST-02`) ; si le réseau (Instagram ou LinkedIn) ne se déduit pas de la page, demande-le. Si aucune page ne porte ce code, dis-le et demande le lien Canva, sans challenger un autre post à la place.
3. **Confirmer en une ligne** le design, le code et le nombre de pages trouvées, puis enchaîner sans attendre.
4. **Challenger directement** avec les étapes 2, 4 et 5 de la méthode du skill : fiche de la campagne, posts précédents de la campagne (même format en priorité), grille commune, critères du format et points propres à la campagne, verdict et version corrigée. Si la légende n'est pas dans le design, challenge le visuel et demande la légende à la fin.

Applique la posture du skill : tu n'as pas à être d'accord avec l'utilisateur, ne valide pas par complaisance et argumente tes désaccords.
