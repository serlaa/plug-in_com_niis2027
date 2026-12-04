# Plugin NIIS 2027 – Pôle comm (v2)

- Skill `niis-challenge-comm` : aide à concevoir puis challenge les posts de la NIIS 2027, campagne par campagne (recrutement des étudiants, sponsors et partenaires, sensibilisation à l'hébergement d'urgence).
- Connecteur Canva officiel (https://mcp.canva.com/mcp) : chaque membre le connecte avec son propre compte Canva (onglet Connecteurs du plugin).

## Installer (et recevoir les mises à jour automatiquement)
- **claude.ai / application Claude :** Personnaliser > Plugins > Ajouter > **Ajouter une marketplace**, entrer `serlaa/plug-in_com_niis2027`, installer le plugin **niis-comm**, puis activer **Synchroniser automatiquement**. Connecter ensuite Canva dans l'onglet Connecteurs du plugin.
- **Claude Code :** `/plugin marketplace add serlaa/plug-in_com_niis2027` puis `/plugin install niis-comm@niis-comm-marketplace`. Activer l'auto-update dans `/plugin` > Marketplaces.

Chaque mise à jour du plugin passe par ce dépôt, avec un nouveau numéro de version dans `.claude-plugin/plugin.json`.
