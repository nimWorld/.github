## Travailler depuis une organisation

| Dépôt d’origine | Fork de travail |
| --- | --- |
| [ThomasValbret/NimAgentLibrary](https://github.com/ThomasValbret/NimAgentLibrary) | [nimWorld/NimAgentLibrary](https://github.com/nimWorld/NimAgentLibrary) |
| [ThomasValbret/nimML](https://github.com/ThomasValbret/nimML) | [nimWorld/nimML](https://github.com/nimWorld/nimML) |
| [ThomasValbret/nimfactory](https://github.com/ThomasValbret/nimfactory) | [nimWorld/nimfactory](https://github.com/nimWorld/nimfactory) |
| [ThomasValbret/Omnitest](https://github.com/ThomasValbret/Omnitest) | [nimWorld/Omnitest](https://github.com/nimWorld/Omnitest) |
| [ThomasValbret/nimgraph](https://github.com/ThomasValbret/nimgraph) | [nimWorld/nimgraph](https://github.com/nimWorld/nimgraph) |

[Comparer les branches sans modifier le code](https://github.com/ForgeandCraps/.github/blob/main/BRANCHES.md)

Un fork conserve un instantané. Vérifier la branche de départ dans la demande de fusion d’origine. Pour `main`, utiliser **Sync fork → Update branch** si GitHub propose une avance simple. En cas de divergence, conserver les deux historiques et examiner les écarts.

1. Partir de la branche et du commit visés par la tâche. Créer une branche de travail distincte.
2. Lire les consignes du dépôt concerné, effectuer le changement et relancer les tests associés.
3. Vérifier la destination de la pull request. Cibler le dépôt d’origine et la branche prévue par le projet. Indiquer la commande, le résultat et les limites.

Les branches du fork n’actualisent pas les pull requests déjà ouvertes sur le dépôt d’origine. Pour reprendre une pull request existante, travailler sur sa branche source si l’accès le permet.

## Choisir une première vérification

Ces projets ont des cycles de publication indépendants. Les commandes ci-dessous sont celles des guides des dépôts. Les exécuter dans le dépôt concerné après avoir vérifié ses prérequis.

| Projet | Première question | Où regarder |
| --- | --- | --- |
| [NimAgent](https://github.com/ThomasValbret/NimAgentLibrary#quickstart) | Quelles actions sont autorisées à l’agent ? | Lire la [carte du SDK](https://github.com/ThomasValbret/NimAgentLibrary/blob/main/docs/sdk_capabilities.md) avant de brancher un outil. L’exemple de démarrage utilise Ollama. |
| [NimML](https://github.com/ThomasValbret/nimML#quick-start) | Le traitement passe-t-il sur mon processeur ? | Commencer par `nimble test`. La cible `testSimd` requiert un processeur x86 avec AVX2 et FMA. |
| [NimFactory](https://github.com/ThomasValbret/nimfactory#build-et-tests) | Les contrats restent-ils valides après une modification ? | Après `nimble setup`, lancer `nimble testf0` puis `nimble test` pour la suite hors ligne. |
| [Omnitest](https://github.com/ThomasValbret/Omnitest) | Quelle révision une campagne a-t-elle réellement testée ? | Consulter les [résultats d’origine](https://github.com/ThomasValbret/Omnitest/tree/results). Comparer le commit enregistré et la branche cible. |

## Du défaut au correctif

```mermaid
flowchart TD
 A["Reproduire sur la révision initiale"] --> B{"Défaut observé ?"}
 B -->|Non| C["Comparer les données et le matériel"]
 B -->|Oui| D["Corriger sur une branche"]
 D --> E["Rejouer le même cas"]
 E --> F{"Test réussi ?"}
 F -->|Non| D
 F -->|Oui| G["Joindre les résultats avant et après à la PR"]
```

Dans un rapport de performance, indiquer aussi le processeur, les options de compilation, les dimensions des entrées et le nombre de répétitions. Isoler le temps de compilation du temps d’exécution.
