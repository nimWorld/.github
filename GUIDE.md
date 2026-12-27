## Travailler depuis une organisation

| Dépôt d’origine | Fork de travail |
| --- | --- |
| [ThomasValbret/NimAgentLibrary](https://github.com/ThomasValbret/NimAgentLibrary) | [nimWorld/NimAgentLibrary](https://github.com/nimWorld/NimAgentLibrary) |
| [ThomasValbret/nimML](https://github.com/ThomasValbret/nimML) | [nimWorld/nimML](https://github.com/nimWorld/nimML) |
| [ThomasValbret/nimfactory](https://github.com/ThomasValbret/nimfactory) | [nimWorld/nimfactory](https://github.com/nimWorld/nimfactory) |
| [ThomasValbret/Omnitest](https://github.com/ThomasValbret/Omnitest) | [nimWorld/Omnitest](https://github.com/nimWorld/Omnitest) |

Un fork conserve un instantané. Vérifier la branche de départ dans la demande de fusion d’origine. Pour `main`, utiliser **Sync fork → Update branch** si GitHub propose une avance simple. En cas de divergence, conserver les deux historiques et examiner les écarts.

1. Partir de la branche et du commit visés par la tâche. Créer une branche de travail distincte.
2. Lire les consignes du dépôt concerné, effectuer le changement et relancer les tests associés.
3. Vérifier la destination de la pull request. Cibler le dépôt d’origine et la branche prévue par le projet. Indiquer la commande, le résultat et les limites.

Les branches du fork n’actualisent pas les pull requests déjà ouvertes sur le dépôt d’origine. Pour reprendre une pull request existante, travailler sur sa branche source si l’accès le permet.
