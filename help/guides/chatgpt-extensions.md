---
title: Configurer les extensions de ChatGPT
description: Configurez les extensions ChatGPT, y compris les points d'entrée globaux également pris en charge dans Claude, avec les exigences et le dépannage.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1906'
ht-degree: 0%
---

# Configurer les extensions de ChatGPT {#chatgpt-extensions}

>[!IMPORTANT]
>
>Les applications LLM sont disponibles pour tous les clients AEM Sites Cloud Service afin qu’ils puissent développer et gérer leurs propres applications. Une fois le comptage commencé, chaque appel d’application est comptabilisé dans les demandes de contenu AEM Sites du client. Adobe annoncera le taux de contrôle et la date de début avant que le contrôle ne prenne effet.

Ces paramètres utilisent les métadonnées d’extension OpenAI et sont configurés dans les **[!UICONTROL Extensions ChatGPT]**. **Les points d’entrée globaux fonctionnent également dans[!DNL Claude]** en utilisant les mêmes métadonnées `openai/` ; aucune configuration distincte n’est nécessaire. La préférence **[!UICONTROL Affichage initial]** s&#39;applique également à [!DNL Claude]. Les points d&#39;entrée de thread et de fichier, les modes d&#39;affichage pris en charge, les mentions du compositeur et les fonctionnalités supplémentaires du widget ChatGPT dans ce guide s&#39;appliquent uniquement à [!DNL ChatGPT].

Utilisez les **[!UICONTROL extensions ChatGPT]** pour permettre aux utilisateurs d&#39;ouvrir directement votre application, de la conserver à côté d&#39;une conversation, d&#39;afficher les fichiers pris en charge ou de rechercher des éléments lors de la composition d&#39;un message.

**Dans ce guide :** Découvrez comment configurer ces fonctionnalités facultatives et ce que les utilisateurs peuvent en faire. Un catalogue de produits en est un exemple ; activez uniquement les fonctionnalités dont votre application a besoin.

Les contours rouges des captures d’écran mettent en surbrillance les commandes utilisées dans les étapes. Il s’agit d’annotations de documentation, et non d’indicateurs d’erreur de l’interface utilisateur.

## Avant de commencer {#before-you-begin}

Vous avez besoin des éléments suivants :

- Application LLM existante, autorisation de la modifier et action de travail pour la tâche. Si l’application affiche **[!UICONTROL Lecture seule]**, voir [Applications en lecture seule](/help/guides/permissions.md#read-only).
- Widget publié pour l’ouverture directe ou l’affichage de fichiers. Les actions de texte uniquement peuvent fournir une recherche de mention, mais pas de points d’entrée.
- `@adobe/llm-apps-runtime` 1.3.0 et, pour les fonctionnalités de widget, `@adobe/llmapps-sdk` 0.2.1, ou des versions ultérieures prises en charge. Demandez au responsable de l’application de confirmer les deux versions et de mettre à jour les scripts de widget diffusés si nécessaire.
- Une application connectée et un client compatible Pour [!DNL ChatGPT], vérifiez la [prise en charge de la plateforme](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support).

>[!IMPORTANT]
>
>Les paramètres **ne créent pas** de visionneuse de fichiers ou n’implémentent pas la recherche. Demandez à votre responsable de préparer d’abord l’[action](/help/guides/customize-handler.md) et le [widget](/help/guides/widgets.md) requis.

## Ouvrir les extensions GPT de conversation {#open-extensions}

1. Ouvrez votre application et sélectionnez **[!UICONTROL Actions]**.
1. Ouvrez l’action à configurer.
1. Sélectionnez l’onglet **[!UICONTROL Extensions ChatGPT]**.

L’onglet est également disponible lors de la création de l’action. Ce guide utilise une action existante et révisée.

Sélectionnez **[!UICONTROL Enregistrer les modifications]** après modification. Pour publier la configuration, suivez [Déployer votre application](/help/guides/deploy-your-app.md), puis [actualiser la connexion ChatGPT](/help/guides/test-in-chatgpt.md#refresh-after-app-changes) ou suivre les [instructions de test du connecteur Claude](/help/guides/test-in-claude.md).

## Choisir l’emplacement d’ouverture de votre application {#configure-entrypoints}

Un **point d’entrée** est un endroit où les utilisateurs ouvrent votre application sans demander au modèle de l’appeler.

>[!NOTE]
>
>Vous pouvez sélectionner plusieurs points d’entrée pour le même widget. Les points d’entrée offrent des moyens supplémentaires de l’ouvrir ; ils ne remplacent pas les appels de conversation normaux. Lorsque l’action est disponible pour le modèle, les personnes peuvent toujours la demander dans le chat et recevoir son widget.

1. Sous **[!UICONTROL Points d’entrée]**, vous pouvez éventuellement saisir une URL d’image HTTPS publique dans **[!UICONTROL URL de l’icône]**. L’icône est partagée par les points d’entrée de cette action. Utilisez une image que vous êtes autorisé à publier.
1. Sous **[!UICONTROL Où les utilisateurs peuvent ouvrir cette application]**, cochez n&#39;importe quelle combinaison des cases suivantes pour le même widget. Ne cochez pas toutes les cases si l’action ne nécessite pas d’ouverture directe.

   | Type&nbsp; | Résultat |
   |---|---|
   | **[!UICONTROL Global]** | Ouvrez le catalogue directement depuis la navigation ChatGPT ou Claude Artifacts |
   | **[!UICONTROL Thread]** | Ouvrez le catalogue sous la forme d’un onglet en regard d’une conversation |
   | **[!UICONTROL Fichier]** | Ouvrez les fichiers correspondants dans votre visionneuse personnalisée |

1. Pour Global ou Thread, vérifiez que l’action fonctionne sans les entrées requises.
1. Pour le fichier , effectuez la configuration ci-dessous.

Par exemple, sélectionnez à la fois Global et Thread pour ouvrir le même widget de catalogue à partir de la navigation ou à côté d’une conversation. Vous pouvez également sélectionner Fichier si le widget prend en charge l’affichage des fichiers. Lorsque Fichier est combiné avec Global ou Thread, ne cochez pas **[!UICONTROL Obligatoire]** pour l’entrée `file` : les lancements de fichiers fournissent toujours l’objet de fichier, mais les lancements globaux et de threads n’ont pas d’entrée. Le gestionnaire et le widget doivent prendre en charge les deux cas. Une action Fichier uniquement peut nécessiter `file`.

![Extensions ChatGPT - Global et Thread sélectionnés pour l&#39;action Accueil, avec le fichier non coché et une URL d&#39;icône facultative partagée](/help/assets/guide-chatgpt-extensions/global-thread-entrypoints.png)

**Résultat attendu :** ouvrez le catalogue directement pour Global dans [!DNL ChatGPT] ou [!DNL Claude], ou sous la forme d’un onglet côté conversation pour Thread dans [!DNL ChatGPT].

### Ouvrir à partir de la navigation ou d’une conversation {#test-global-thread}

Les captures d’écran fournies par l’utilisateur ci-dessous illustrent le tableau de bord **Accueil** plutôt que l’exemple de catalogue. La navigation et l’emplacement des menus peuvent varier en fonction du client.

Dans **[!DNL ChatGPT]**, pour **Global**, ouvrez le menu de navigation et sélectionnez le point d’entrée de votre application. Dans cet exemple, le point d’entrée est **Accueil**.

![Fenêtre complète de conversation GPT avec le menu de navigation ouvert et Accueil mis en surbrillance comme point d’entrée global](/help/assets/guide-chatgpt-extensions/global-entrypoint-menu.png)

Vérifiez que le tableau de bord s’ouvre en plein écran, avec le rail de navigation toujours disponible.

![Fenêtre Full ChatGPT affichant le tableau de bord de l&#39;Accueil ouvert à partir du point d&#39;entrée global](/help/assets/guide-chatgpt-extensions/global-entrypoint-open.png)

Pour le **thread**, ouvrez le menu de conversation, sélectionnez **[!UICONTROL Plug-ins]** et choisissez le point d’entrée. Vérifiez que le widget s’ouvre à côté de la conversation sans avoir besoin d’une nouvelle invite.

![Fenêtre complète de conversation GPT avec la barre latérale, la conversation floue et le tableau de bord d&#39;accueil ouvert à côté](/help/assets/guide-chatgpt-extensions/thread-entrypoint-open.png)

>[!IMPORTANT]
>
>[!DNL Claude] prend également en charge **points d’entrée globaux** à l’aide des mêmes `openai/` métadonnées. Aucune configuration distincte n’est nécessaire.

Nécessite **Claude Pro, Max, Ultra, Team ou Enterprise** avec la [nouvelle expérience Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude); non disponible sur Free.

Pour ouvrir un point d’entrée global dans **[!DNL Claude]** :

1. [Connectez votre application à Claude](/help/guides/test-in-claude.md#add-the-custom-connector).
1. Select **[!UICONTROL Artefacts]** dans la barre latérale. Sous **[!UICONTROL Créer quelque chose de nouveau]**, sélectionnez le point d’entrée de votre application. Faites défiler la ligne si nécessaire.
1. Vous pouvez également sélectionner **+** à côté de **[!UICONTROL Artefacts]** dans la barre latérale et choisir le point d’entrée dans le menu. Dans cet exemple, sélectionnez **Accueil** sous l’application connectée **tester les applications llm**.

![Menu Artefacts Claude affichant le point d&#39;entrée global d&#39;accueil pour le connecteur d&#39;applications llm de test connecté](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-menu.png)

**Résultat attendu :** Le widget Accueil s’ouvre directement dans [!DNL Claude] sans invite ni paramètres d’entrée.

![Claude affichant le tableau de bord Accueil ouvert à partir d&#39;un point d&#39;entrée global, avec Claude hôte et mode d&#39;affichage plein écran](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-open.png)

### Ouvrez un fichier pris en charge dans votre application {#file-entrypoint}

Les points d&#39;entrée de fichier nécessitent un bureau [!DNL ChatGPT].

Pour une visionneuse de catalogue CSV préparée :

1. Select la case à cocher **[!UICONTROL Fichier]**, sélectionnez **[!UICONTROL Ajouter une extension]** et saisissez `.csv`. Ajoutez chaque extension prise en charge dans son propre champ.
1. Sous **[!UICONTROL Détails de l’action]** > **[!UICONTROL Paramètres d’entrée]**, confirmez un paramètre **Objet** nommé `file` qui accepte `name` et `resourceUri`. La sélection de Fichier ajoute une entrée Objet facultative s&#39;il n&#39;existe aucun paramètre `file` ; vérifiez toute définition existante. Aucune autre entrée ne peut être requise. Garder `file` facultatif si Global ou Thread est également sélectionné.
1. Dans un client de bureau pris en charge, ouvrez un fichier `.csv` non sensible avec votre application.

**Résultat attendu :** Votre widget affiche le fichier. L’enregistrement des modifications nécessite en outre une prise en charge des modifications implémentée et un fichier accessible en écriture.

>[!IMPORTANT]
>
>Les points d’entrée de fichier sont différents des paramètres du fichier chargé. Ils reçoivent une référence de ressource de fichier ouvert, et non une URL de téléchargement de chargement ou un ID de fichier.

## Choisir l’affichage de l’application {#display-settings}

Sous **[!UICONTROL Mode d&#39;affichage]** :

1. Select des **[!UICONTROL modes d’affichage des ressources pris en charge par le widget]** : **[!UICONTROL En ligne]**, **[!UICONTROL Plein écran]**, ou les deux. Ne cochez pas ces deux options pour utiliser les paramètres par défaut de l&#39;hôte.
1. Définissez **[!UICONTROL Affichage initial]** sur **[!UICONTROL Hôte par défaut]**, **[!UICONTROL En ligne]** ou **[!UICONTROL Plein écran]**. Si vous avez sélectionné les modes pris en charge, le mode initial doit être inclus. La même préférence s’applique lorsque le modèle lance le widget et dans [!DNL Claude].

Il s’agit des préférences ; l’hôte choisit la présentation finale. Le mode Plein écran ne crée pas d’onglet de panneau latéral : utilisez un point d’entrée Thread pour cela.

![Mode d&#39;affichage : affichage intégré et plein écran décoché et affichage initial défini sur Hôte par défaut ; les contours rouges marquent les deux paramètres](/help/assets/guide-chatgpt-extensions/display-settings.png)

Vérifiez que le widget reste utilisable dans chaque mode que vous annoncez.

## Laisser les personnes trouver des ressources dans le compositeur {#composer-mentions}

Les mentions du compositeur permettent aux utilisateurs de rechercher et de sélectionner des éléments de catalogue lors de l’écriture d’un message. Utilisez une action qui renvoie déjà des résultats de recherche sélectionnables.

Utilisez le bureau [!DNL ChatGPT] ou le navigateur de travail, et non le Web [!DNL ChatGPT] classique.

1. Ouvrez l’action de recherche et sélectionnez **[!UICONTROL Détails de l’action]**.
1. Confirmez une entrée de **chaîne** nommée `query` qui accepte du texte vide, sans autres entrées requises.
1. Dans les **[!UICONTROL paramètres LLM]**, activez **[!UICONTROL Conseils en lecture seule]** et **[!UICONTROL Afficher comme widget dans la surface de l’application]**. L’action de recherche doit être en lecture seule.
1. Dans **[!UICONTROL Extensions ChatGPT]**, activez **[!UICONTROL Activer les mentions du compositeur]**.
1. Un seul fournisseur est autorisé par application. Si vous en remplacez un, désactivez les mentions sur l&#39;ancien fournisseur et enregistrez-le avant d&#39;activer le nouveau fournisseur.

**Résultat attendu :** recherchez un produit connu dans la recherche de mention du compositeur de l’application, sélectionnez-le et confirmez que la ressource prévue est référencée dans le message.

Le paramètre de visibilité rend l’action de recherche disponible pour l’application. Le fournisseur n’a pas besoin de son propre widget visuel.

L’exemple suivant utilise **Mentions de recherche**, une action de recherche textuelle uniquement qui recherche des documents synthétiques plutôt que le catalogue. Son entrée `query` est une **chaîne** avec l’attribut **Obligatoire** décoché.

![Détails de l’action Mentions de recherche - entrée de chaîne facultative nommée requête](/help/assets/guide-chatgpt-extensions/composer-mentions-query.png)

Dans l&#39;onglet **[!UICONTROL Extensions ChatGPT]** de la même action, **[!UICONTROL Activer les mentions du compositeur]** est activé.

![Rechercher des mentions - les mentions du compositeur sont activées pour une action en mode texte uniquement](/help/assets/guide-chatgpt-extensions/composer-mentions.png)

Si une autre action fournit déjà la recherche de mention, le bouton (bascule) n’est pas disponible et un avertissement identifie cette action. Désactivez les mentions sur le fournisseur existant et enregistrez-les avant d&#39;activer un remplacement.

![Les mentions du compositeur ne sont pas disponibles, car les mentions de recherche fournissent déjà la recherche de mention pour l&#39;application](/help/assets/guide-chatgpt-extensions/composer-mentions-conflict.png)

## Fonctionnalités supplémentaires du widget ChatGPT {#additional-widget-features}

Le SDK prend également en charge les liens profonds spécifiques au ChatGPT, le contexte de sélection étendu, les brouillons modifiables et le ciblage des conversations. Ils nécessitent une implémentation de widget, pas un autre commutateur dans cet onglet.

| Si votre widget fournit | Tester |
|---|---|
| Lien vers un élément | Ouvrez le lien et confirmez que le produit prévu s’affiche |
| Contexte de sélection | Sélectionnez un produit non sensible et posez une question à son sujet |
| Contrôle de brouillon ou de nouvelle conversation | Confirmez que le message s’ouvre comme prévu et qu’un brouillon n’est pas automatiquement envoyé |

La messagerie de widget de base et d’autres API SDK standard ne sont pas accessibles uniquement via ChatGPT. Demandez à votre responsable quelles extensions votre widget implémente ; consultez la [documentation de SDK](https://www.npmjs.com/package/@adobe/llmapps-sdk).

## Modification ou suppression d’une extension {#change-or-remove}

Dans le même onglet, décochez la case du point d&#39;entrée ou désactivez **[!UICONTROL Activer les mentions du compositeur]**. Effacez le fichier s’il ne reste aucune extension. Pour supprimer l’icône partagée, sélectionnez **[!UICONTROL Effacer l’icône]**. Pour restaurer les paramètres d&#39;affichage par défaut, effacez les modes pris en charge et définissez **[!UICONTROL Affichage initial]** sur **[!UICONTROL Hôte par défaut]**.

La suppression d’un point d’entrée ne supprime pas les fichiers d’action ou d’utilisateur. Voir [règles et définitions de champ](/help/reference/reference-docs.md#chatgpt-extension-fields).

## Résolution des problèmes {#troubleshooting}

| Ce que vous voyez | Que faire |
|---|---|
| Fonctionnalité ou commandes manquantes | Vérifiez la prise en charge du client [1. &#x200B;](#before-you-begin)Pour les points d’entrée, vérifiez qu’un widget est configuré. La compatibilité Claude s’applique uniquement aux points d’entrée globaux ; connectez l’application et recherchez des artefacts |
| Enregistrement des rapports avec une entrée requise incompatible | Approvisionnement global/de thread sans entrées, le fichier fournit `file` et mentionne l’approvisionnement `query`. Demandez au responsable de résoudre l’incohérence ; ne supprimez pas une entrée dont l’action a besoin |
| Échec de la configuration ou de l’affichage des fichiers | Ajoutez une extension prise en charge, confirmez l’entrée Objet `file` et utilisez un client de bureau compatible. Le widget doit implémenter ce format de fichier |
| Échec de l’enregistrement du fichier | Confirmez la prise en charge de la modification et l’autorisation d’écriture. Réconcilier les conflits au lieu de remplacer le contenu plus récent ; réduire le contenu surdimensionné |
| Impossible d’enregistrer l’URL de l’icône | Saisissez une URL d’image ou de données valide, ou effacez l’icône facultative. Préférer une URL d’image HTTPS publique |
| Le paramètre d’affichage est rejeté ou ignoré | Incluez le mode initial parmi les modes pris en charge. L’hôte contrôle la présentation finale |
| Les mentions ne peuvent pas être activées | Vérifiez le comportement en lecture seule, la visibilité de l’application et l’entrée `query`. Enregistrez la suppression de l’ancien fournisseur avant d’activer son remplacement |
| La recherche ne renvoie aucun élément ou une erreur | Essayez un élément connu. Les résultats vides peuvent être valides ; signalez les éléments connus manquants ou les erreurs au responsable de la recherche |
| Impossible de charger les actions | Utiliser **[!UICONTROL Réessayer de charger les actions de l’application]** lorsqu’elles sont proposées |
| Échec de la création du brouillon | Vérifiez le support client. N’envoyez pas automatiquement un message conçu comme brouillon |
| Les modifications enregistrées sont manquantes | Déployez dans l’environnement testé, actualisez la connexion et vérifiez que les modifications du widget sont publiées. |
| Le point d’entrée des paramètres non pris en charge bloque l’enregistrement | Select les cases à cocher globales, de threads ou de fichiers prises en charge, ou laissez-les toutes décochées |

Pour obtenir de l’aide, enregistrez l’application, l’environnement, le client, l’étape en échec et l’erreur visible. N’incluez pas de jetons, d’URL privées ou de données sensibles.

## Prochaines étapes {#whats-next}

- [Déploiement de l’application](/help/guides/deploy-your-app.md)
- [Tester votre application LLM en tant que plug-in ChatGPT](/help/guides/test-in-chatgpt.md)
- [Personnaliser un widget généré](/help/guides/widgets.md)
