# Utilisation de l’IA

Le TP2 Web reprend l’interface du TP1. La feuille de style `mycsslayout.css`, le script `script.js` et les deux fichiers de configuration `web.xml` et `faces-config.xml` sont identiques dans les deux projets.

- Problème rencontré — adapter la page du TP1 à un service LangChain4j et à une mémoire de vue.
- Raison du recours à l’IA — réutiliser le code local, préparer le build et relever le résultat de la recette.
- Réponse — l’assistant a adapté la page `index.xhtml` du TP1 et relié le bean `Bb` au nouveau client `LlmClient`. Ce client garde les 20 derniers messages de la conversation.
- Limite constatée à la lecture du code — la classe CDI déclare `Serializable`, mais le proxy IA et la mémoire d’exécution ne sont pas conçus pour une sérialisation complète de la vue. Une passivation ou une réplication qui tente de sérialiser ces champs reste hors du scénario visé.

## Ce que j’ai appris

J’ai compris comment les différentes parties du chat fonctionnent ensemble. Quand on envoie une question, `Bb` la transmet à `LlmClient`, qui utilise la mémoire de la conversation pour interroger Gemini. `Bb` ajoute ensuite la réponse à l’historique affiché sur la page.
