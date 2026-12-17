# Plugin NIIS 2027 – Pôle comm (v2)

- Skill `niis-challenge-comm` : aide à concevoir puis challenge les posts de la NIIS 2027, campagne par campagne (recrutement des étudiants, sponsors et partenaires, sensibilisation à l'hébergement d'urgence). Sur demande, crée aussi l'idée dans le Canva de la campagne, après confirmation de la campagne.
- Connecteur Canva officiel (https://mcp.canva.com/mcp) : chaque membre le connecte avec son propre compte Canva (onglet Connecteurs du plugin).
- Commande `/challenge-post #sens CAI-01` (ou `#recr ST-02`, `#spon PO-01`) : retrouve le post dans le Canva de la campagne et le challenge directement.
- Commande `/challenge-dernier-post` : va chercher le dernier post créé dans les designs Canva NIIS 2027 et le challenge.

## Installer (et recevoir les mises à jour automatiquement)
- **claude.ai / application Claude :** Personnaliser > Plugins > Ajouter > **Ajouter une marketplace**, entrer `serlaa/plug-in_com_niis2027`, installer le plugin **niis-comm**, puis activer **Synchroniser automatiquement**. Connecter ensuite Canva dans l'onglet Connecteurs du plugin.
- **Claude Code :** `/plugin marketplace add serlaa/plug-in_com_niis2027` puis `/plugin install niis-comm@niis-comm-marketplace`. Activer l'auto-update dans `/plugin` > Marketplaces.

Chaque modification envoyée sur la branche `main` de ce dépôt est une mise à jour : pas de numéro de version à changer. Les modifications faites ailleurs (par exemple directement dans Personnaliser > Plugins) n'arrivent pas chez les autres.
