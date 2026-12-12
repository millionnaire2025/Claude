# Rapport emails – 2026-12-12 – 9h

## ⚠️ Erreur technique – Routine non exécutée

---

### Type d'erreur
**Authentification Gmail expirée** – L'accès à la boîte mail est impossible car la session Gmail (via MCP) a expiré et demande une reconnexion.

### Ce qui a été tenté
1. Appel de l'outil `search_threads` pour récupérer les emails non lus des dernières 24 heures → **Refus : session expirée**
2. Appel de `list_labels` pour tester la reconnexion automatique → **Refus : session expirée**

### Ce que tu dois faire

**Pour relancer la routine email :**

1. Ouvre [claude.ai](https://claude.ai) dans ton navigateur.
2. Va dans **Paramètres → Connexions** (ou clique sur `/mcp` dans une session Claude Code).
3. Reconnecte le serveur **Gmail** (clique sur "Se reconnecter" ou "Réautoriser").
4. Reviens dans cette session et relance la tâche, ou attends la prochaine exécution planifiée à 9h.

---

## Résumé de la routine

- **0 emails traités** (accès impossible)
- **0 brouillons créés**
- **Problème rencontré :** Authentification Gmail expirée – reconnexion manuelle requise.

---

*Rapport généré automatiquement le 2026-12-12 à 9h*
