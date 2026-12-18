---
title: Création de votre application
description: Créez une application Adobe LLM dans le laboratoire à partir de votre site web ou en ajoutant vos propres référentiels à Cloud Manager.
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# Création de votre application {#create-first-app}

>[!IMPORTANT]
>
>Les applications LLM sont disponibles pour tous les clients AEM Sites Cloud Service afin qu’ils puissent développer et gérer leurs propres applications. Une fois le comptage commencé, chaque appel d’application est comptabilisé dans les demandes de contenu AEM Sites du client. Adobe annoncera le taux de contrôle et la date de début avant que le contrôle ne prenne effet.

Une application LLM a besoin de deux référentiels, l’un pour ses gestionnaires d’actions et l’autre pour ses widgets, ainsi que des services qui les exécutent. Comme expliqué dans la [présentation](/help/overview/overview.md#key-concepts), un **gestionnaire d’action** effectue une tâche, telle que la recherche de produits, tandis qu’un **widget** présente le résultat sous la forme d’une expérience interactive dans la conversation. [!DNL Adobe I/O Runtime] exécute les gestionnaires déployés et [!DNL Edge Delivery Services] fournit les widgets.

**Dans ce guide :** Découvrez comment choisir entre le laboratoire et vos propres référentiels, et comment créer l’application avec chaque option. Ensuite, testez l’application Playground ou continuez à [Créer des actions](/help/guides/creating-actions.md) pour une application avec vos propres référentiels.

## Choisir comment créer votre application {#choose-option}

Ouvrez les [applications Adobe LLM](https://experience.adobe.com/llm-apps). La page d’accueil offre deux façons de créer une application :

![Page d&#39;accueil — Créer une application LLM et essayer dans Playground ; les contours rouges marquent les deux options](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Essayer dans le terrain de jeu]** | **[!UICONTROL Créer une application LLM]** |
|---|---|---|
| Utilisez-le pour | Explorez l’expérience en quelques minutes avec une application prête à tester créée à partir de votre site web. | Créer une application dans les référentiels que vous détenez. |
| Vous fournissez | Un nom d’application, l’URL de votre site web, un programme et un environnement AEM, ainsi qu’une région de données. | Deux référentiels ont été ajoutés à [!DNL Cloud Manager], un nom d’application, un environnement AEM et une région de données. Vous avez également besoin de [autorisations dans cet environnement](/help/guides/permissions.md#own-repositories). |
| Référentiels | Adobe les crée et les héberge sur [!DNL GitHub]. Vous pouvez inviter des collaborateurs à y travailler. | Vos référentiels, sur [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] ou [!DNL Azure DevOps]. |
| Actions | Adobe analyse votre site web, génère les actions, les révise et déploie automatiquement l’application dans l’environnement d’évaluation, généralement en 30 à 40 minutes. | Vous pouvez lancer la génération d’actions à partir de la page de l’application ou créer des actions vous-même, puis les examiner et les déployer. |

L’interface utilisateur décrit le laboratoire comme un environnement sandbox : votre site web de production, vos applications et vos configurations existantes ne sont pas modifiés. Le déplacement d’une application Playground vers vos propres référentiels n’est pas encore disponible. Voir [Déplacer vers vos propres référentiels](#move-to-your-own-repositories).

## Créer une application de terrain de jeu {#playground}

1. Sur la page d’accueil, sélectionnez **[!UICONTROL Essayer dans le terrain de jeu]**. Vous pouvez également sélectionner **[!UICONTROL Créer une application de terrain de jeu]** dans le menu en regard de **Votre application** sur la page d’une application avec vos propres référentiels.
1. Saisissez le **[!UICONTROL nom de l&#39;application LLM]**. Utilisez un nom qui identifie la marque ou l&#39;expérience, tel que *Café Frescopa*.
1. Saisissez l’**[!UICONTROL URL]** d’un site web public qui représente les produits, services ou tâches du client de votre marque, par exemple `https://frescopa.coffee/`. La plateforme analyse ce site web pour générer les actions de l&#39;application. Utilisez un site web que vous êtes autorisé à analyser.
1. Sous **[!UICONTROL Qui peut gérer cette application ?]**, sélectionnez le **[!UICONTROL programme AEM]** et l&#39;**[!UICONTROL environnement AEM]** auquel l&#39;application appartient. Votre programme et votre environnement AEM ne sont pas modifiés.
1. Dans la région de données **[!UICONTROL Informations sur l’application]**, choisissez **[!UICONTROL États-Unis (US)]** ou **[!UICONTROL Europe (UE)]**.
1. Sélectionnez **[!UICONTROL Créer Une Application]**.

![Créer votre application LLM — Détails de l&#39;application Playground avec le nom de l&#39;application, l&#39;URL du site web, un programme AEM sélectionné et un environnement AEM (noms masqués), et la région de données ; les lignes rouges qui peuvent gérer cette application ?](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>Le programme AEM, l’environnement AEM et la région de données Informations sur l’application ne peuvent pas être modifiés une fois l’application créée. La région détermine l’emplacement de stockage des données Application Insights de l’application.

Pour quitter sans créer l’application, sélectionnez **[!UICONTROL Annuler]**, puis **[!UICONTROL Ignorer]**.

### Attendez que le terrain de jeu soit prêt {#playground-setup}

La page de l’application affiche **[!UICONTROL Nous sommes en train de configurer votre terrain de jeu]** avec l’étape actuelle, de la configuration de l’espace de travail à la création des actions, en passant par la création de l’environnement de test. La configuration prend généralement entre 30 et 40 minutes. Vous pouvez quitter la page ; la configuration se poursuit en arrière-plan.

Lors de la configuration, la plateforme :

1. Crée les référentiels de l’application et connecte le site du widget.
1. Analyse le site web et identifie les tâches client pour l’application.
1. Génère les actions suivantes : métadonnées, gestionnaires avec tests et widgets.
1. passe en revue les actions générées et déploie l’application dans l’environnement d’évaluation ;

Si la configuration échoue, lisez le message sous **[!UICONTROL L&#39;installation ne s&#39;est pas terminée]** et sélectionnez **[!UICONTROL Réessayer]**. Si la page ne peut pas vérifier la progression, l’installation se poursuit en arrière-plan ; sélectionnez **[!UICONTROL Vérifier à nouveau]**. Si la page indique **[!UICONTROL Votre application n’a pas été déployée dans l’environnement intermédiaire]**, [passez en revue les actions](/help/guides/creating-actions.md#review-generated-actions) et [déployez l’application](/help/guides/deploy-your-app.md) vous-même.

>[!IMPORTANT]
>
>Les gestionnaires générés utilisent des données d’exemple représentatives de votre site web. Playground ne connecte pas votre application aux API de production, aux inventaires en direct, aux services de paiement ou aux systèmes de réservation.

### Utiliser le terrain de jeu {#use-the-playground}

Une fois la configuration terminée, la page de l’application affiche **Votre chemin d’accès au lancement** et **Comment utiliser le terrain de jeu** :

![Page de l’application Playground : chemin d’accès au lancement, lien de l’environnement de test, actions générées avec prévisualisations de widget et déploiement ; les contours rouges indiquent Copier l’URL, Gérer les actions et Déployer.](/help/assets/guide-infrastructure/playground-home.png)

1. **Testez votre application et partagez le lien avec vos coéquipiers.** Sélectionnez **[!UICONTROL Copier l’URL]** pour copier le lien **[!UICONTROL Environnement de test]**, l’URL du serveur MCP d’évaluation de l’application. Utilisez-le pour tester l&#39;application dans [ChatGPT](/help/guides/test-in-chatgpt.md) ou [Claude](/help/guides/test-in-claude.md) et partagez-le avec votre équipe. Select **[!UICONTROL Consultez les instructions]** pour obtenir des conseils sur les tests.
1. **Vérifiez les actions et les widgets que nous avons créés pour vous.** Chaque carte affiche une action et un aperçu de son widget. Select **[!UICONTROL Gérer les actions]** pour ouvrir les actions, les modifier ou en ajouter de nouvelles. Voir [Vérifier les actions générées](/help/guides/creating-actions.md#review-generated-actions).
1. **Personnalisez votre application et déployez vos modifications.** Modifiez la logique commerciale dans le référentiel de gestionnaires ou l’interface utilisateur dans le référentiel de widgets, puis sélectionnez **[!UICONTROL Déployer]**. Sélectionnez **[!UICONTROL Guide de personnalisation]** pour obtenir de l’aide. Voir [Personnalisation d’un gestionnaire généré](/help/guides/customize-handler.md) et [Personnalisation d’un widget généré](/help/guides/widgets.md).

### Utiliser les référentiels de terrain de jeu {#playground-repository-access}

Adobe héberge les référentiels de l’application Playground sur [!DNL GitHub]. Pour y travailler, ouvrez les **[!UICONTROL Paramètres]** de l’application, puis **[!UICONTROL Général]**. Sous **[!UICONTROL Accès au référentiel]** :

1. Saisissez un **[!UICONTROL nom d’utilisateur GitHub]**. Les collaborateurs n’ont pas besoin d’appartenir à votre organisation.
1. Sous **[!UICONTROL Accès]**, sélectionnez **[!UICONTROL Peut modifier]** ou **[!UICONTROL Peut afficher]**.
1. Sélectionnez **[!UICONTROL Inviter]**.

![Paramètres d’application : section de référentiel avec des noms de référentiel masqués et accès au référentiel avec les contrôles de nom d’utilisateur, d’accès et d’invitation GitHub décrits](/help/assets/guide-infrastructure/playground-repository-access.png)

Chaque invitation donne accès aux deux référentiels. Une application peut avoir jusqu’à 10 collaborateurs. La section **[!UICONTROL Référentiel]** ci-dessus répertorie les référentiels ; ils ne peuvent pas être modifiés une fois l’application créée.

### Déplacer vers vos propres référentiels {#move-to-your-own-repositories}

**Votre chemin d’accès au lancement** se poursuit avec **Migration**, **Envoi aux plateformes** et **Activation**. La migration d’une application Playground vers vos propres référentiels n’est pas encore disponible. Pour passer aux référentiels que vous possédez maintenant, [créez une application avec vos propres référentiels](#your-own-repositories) ; la plateforme génère toujours ses actions à partir de votre site web. Vous pouvez également contacter l’assistance AEM pour obtenir de l’aide sur le déplacement de l’application.

## Créer une application avec vos propres référentiels {#your-own-repositories}

Sur la page d’accueil, sélectionnez **[!UICONTROL Créer une application LLM]**. Vous pouvez également sélectionner **[!UICONTROL Créer une application]** dans le menu en regard de **Votre application** sur la page d’une application avec vos propres référentiels. L&#39;assistant **[!UICONTROL Créer votre application LLM]** comporte trois étapes :

**Configuration de l&#39;infrastructure d&#39;action → Configuration de l&#39;infrastructure de widget → Détails de l&#39;application.**

[!DNL LLM Apps] atteint vos référentiels via [!DNL Cloud Manager], à l’aide de votre compte Adobe. Vous n&#39;installez pas d&#39;application [!DNL GitHub].

### Avant de commencer {#own-repositories-prerequisites}

- Les autorisations de gestion des applications dans l&#39;environnement AEM auquel l&#39;application appartiendra : l&#39;accès à son programme [!DNL Cloud Manager], le rôle **Développeur**, un droit [!DNL App Builder] et l&#39;appartenance à l&#39;environnement **Administrateurs AEM**. Voir [Autorisations de création et de gestion des applications](/help/guides/permissions.md).
- Deux référentiels dans le même programme [!DNL Cloud Manager], un pour les gestionnaires d’action et un pour les widgets. Les référentiels vides conviennent, y compris un référentiel contenant uniquement le fichier LISEZ-MOI et son hôte Git créés.
- Les deux référentiels [&#x200B; ont été ajoutés à Cloud Manager](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) en tant que référentiels privés, avec la propriété validée et le statut **Prêt**. [!DNL Cloud Manager] doit pouvoir y écrire ; un jeton d&#39;accès en lecture seule ne suffit pas.

Seuls les référentiels que vous hébergez sont répertoriés. Les référentiels hébergés par Adobe dans [!DNL Cloud Manager] ne sont pas pris en charge.

#### Votre référentiel de widgets est un site Edge Delivery Services {#widget-repository-is-an-eds-site}

Les widgets sont diffusés à partir d’un site [!DNL Edge Delivery Services] (EDS) et votre référentiel de widgets contient le code de ce site. Assurez-vous que le référentiel de widgets appartient ou appartiendra à un site EDS. Vous pouvez en configurer un de deux manières différentes :

- **N’importe quel fournisseur Git, avec votre propre Git.** Créez le site EDS dans [!DNL Cloud Manager] et liez-le à votre référentiel avec **Apportez votre propre Git**. [!DNL Cloud Manager] synchronise ensuite le code du référentiel avec le site. Effectuez cette opération avant de démarrer l’assistant. Voir [Apporter votre propre Git](https://www.aem.live/developer/byo-git).
- **Un référentiel [!DNL GitHub], avec synchronisation du code AEM.** Configurez vous-même le site EDS, comme indiqué dans le tutoriel [Edge Delivery Services](https://www.aem.live/developer/tutorial). L’assistant vous guide tout au long de l’installation de la synchronisation du code AEM et de la vérification de l’accès après avoir validé le référentiel.

L’étape du widget détecte la casse à appliquer. Voir [Configurer l’infrastructure du widget](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Même si votre société dispose déjà d’un site EDS, créez un site EDS distinct pour vos widgets [!DNL LLM Apps].

>[!NOTE]
>
>Pour un référentiel vide, la validation écrit les fichiers de projet initiaux. Sélectionnez les référentiels destinés à cette application avant de sélectionner **[!UICONTROL Valider le référentiel]**.

### Configurer l’infrastructure d’action

Le référentiel d’actions contient les tests et gestionnaires côté serveur qui s’exécutent lorsqu’une plateforme LLM appelle une action.

1. Sous **[!UICONTROL Programme Cloud Manager]**, sélectionnez le programme contenant votre référentiel d’actions.
2. Sous **[!UICONTROL Référentiel Cloud Manager]**, sélectionnez le référentiel d’actions. S’il est manquant, ajoutez-le dans [!DNL Cloud Manager] avec **[!UICONTROL Accédez à Cloud Manager]**, puis actualisez la liste.
3. Sélectionnez **[!UICONTROL Valider le référentiel]**. La validation initialise un référentiel vide avec le modèle standard Applications LLM Adobe . Un référentiel existant doit contenir un projet d’actions compatible.
4. Lorsque **[!UICONTROL Référentiel validé]** apparaît, sélectionnez **[!UICONTROL Étape suivante]**.

![Configuration de l&#39;infrastructure d&#39;action — Programme Cloud Manager et référentiel sélectionnés, avec référentiel validé](/help/assets/guide-infrastructure/action-repository.png)

La plateforme transmet le code d’action généré à une branche de ce référentiel. Sélectionner **[!UICONTROL Marquer comme révisé]** fusionne la branche. Voir [Création d’actions](/help/guides/creating-actions.md).

### Configurer l’infrastructure du widget {#set-up-the-widget-infrastructure}

Les widgets sont des réponses visuelles facultatives jointes à des actions, telles que des cartes de produits ou des formulaires de réservation. Edge Delivery Services (EDS) les diffuse à partir d’un site qui utilise votre référentiel de widgets.

1. Sous **[!UICONTROL Source du widget]**, sélectionnez **[!UICONTROL Sélectionner manuellement le référentiel du widget]**.

   ![Configuration de l’infrastructure des widgets — Source des widgets avec Sélection manuelle du référentiel des widgets](/help/assets/guide-infrastructure/widget-source.png)

2. Le programme **[!UICONTROL Cloud Manager]** est le programme du référentiel d&#39;actions et ne peut pas être modifié.
3. Sous **[!UICONTROL Référentiel Edge Delivery Services]**, sélectionnez le référentiel de widgets. Ne sélectionnez pas le référentiel d’actions.
4. Sélectionnez **[!UICONTROL Valider le référentiel]**. La validation initialise un référentiel vide avec le modèle AEM. Un référentiel existant doit être un projet EDS compatible.

La suite dépend de l’emplacement d’hébergement du référentiel de widgets.

#### Référentiel de widgets sur un autre fournisseur (apporter votre propre Git) {#widget-repository-byog}

Pour un référentiel sur [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] ou [!DNL GitHub Enterprise], la validation trouve le site EDS lié par [!DNL Cloud Manager] au référentiel. L’assistant affiche le site sous **[!UICONTROL Site Edge Delivery Services]**.

![Configuration de l’infrastructure des widgets : référentiel de widgets validé et site Edge Delivery Services sur lequel Cloud Manager le synchronise](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] synchronise le code du référentiel avec ce site. Vous n’avez donc pas besoin de synchroniser le code AEM. Sélectionnez **[!UICONTROL Étape suivante]**.

Si la validation signale qu’aucun site n’est lié, liez le référentiel à un site EDS dans [!DNL Cloud Manager] avec **Apportez votre propre Git**, puis validez à nouveau. Voir [Apporter votre propre Git](https://www.aem.live/developer/byo-git).

#### Référentiel de widgets sur GitHub {#widget-repository-github}

Un référentiel [!DNL GitHub] utilise la synchronisation de code AEM pour publier son code. Après la validation, l’assistant affiche **[!UICONTROL Installer la synchronisation du code AEM]**. Utilisez le même compte Adobe pour [!DNL LLM Apps], l’accès au site AEM et l’accès en écriture aux données numériques.

##### Configurer l’accès au site AEM {#aem-site-access}

**Nouvelle installation :** Sélectionnez **[!UICONTROL Installer la synchronisation du code AEM]** et octroyez-lui l’accès au référentiel de widgets. Terminez l’assistant de configuration sur la page de confirmation de l’installation pour vous ajouter en tant qu’administrateur du site.

**Site EDS existant :** Conservez l’installation de la synchronisation du code AEM et vérifiez qu’elle couvre le référentiel de widgets sélectionné. Demandez à un administrateur de site existant d’ouvrir AEM User Admin à l’adresse `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` et d’ajouter votre compte Adobe avec le rôle `admin`. Vous n’avez pas besoin de réinstaller la synchronisation du code.

Remplacez `<org>` et `<site>` par les noms de votre organisation et de votre site AEM. L’administrateur de votre site peut confirmer ces valeurs.

##### Accorder un accès en écriture aux données numériques {#da-write-access}

Pour les sites nouveaux et existants, demandez à un administrateur d’organisation DA de :

1. Ouvrez la configuration DA à l’adresse `https://da.live/config#/<org>/`, en remplaçant `<org>` par l’organisation DA qui stocke le contenu de votre site.
2. Ouvrez la feuille **autorisations**. S’il n’existe pas, sélectionnez **[!UICONTROL Ajouter une feuille]**, nommez-la `permissions` et ajoutez les en-têtes de colonne **chemin**, **groupes** et **actions**. Vous pouvez également ajouter une colonne **commentaires** pour décrire chaque règle.
3. Ajoutez une ligne accordant à votre compte Adobe l’accès en écriture à tout le contenu du site : utilisez le chemin de contenu du site dans **chemin**, l’adresse e-mail de votre compte Adobe dans **groupes** et `write` dans **actions**. Enregistrez la configuration.

   Feuille d’autorisations ![DA montrant des exemples de comptes dans la colonne groupes et un accès en écriture dans la colonne actions](/help/assets/guide-infrastructure/da-write-permissions.png)

   La capture d’écran utilise des comptes fictifs. Remplacez `widget-author@example.com` par l’e-mail de votre compte Adobe et utilisez le chemin d’accès au contenu de votre site au lieu de l’exemple `/ + **` à l’échelle de l’organisation. La ligne `CONFIG` est destinée aux administrateurs de configuration ; vous n’avez pas besoin de la modifier pour accorder l’accès au contenu.

Les rôles de site AEM n’accordent pas l’accès en écriture DA. Vous n’avez pas besoin d’un accès en écriture à l’échelle de l’organisation.

Pour plus d&#39;informations sur la configuration des autorisations DA, voir [Autorisations et sécurité](https://www.aem.live/docs/ew/administering/permissions).

##### Validation de la configuration d’AEM {#validate-aem-setup}

1. Revenez à [!DNL LLM Apps] et sélectionnez **[!UICONTROL Valider la configuration AEM]**.
2. Lorsque **[!UICONTROL Configuration d’AEM vérifiée]** apparaît, sélectionnez **[!UICONTROL Étape suivante]**.

Si la validation échoue, suivez le message pour vérifier [l’accès au site AEM](#aem-site-access) ou l’accès en écriture [DA](#da-write-access), puis validez à nouveau.

>[!NOTE]
>
>L’assistant marque **[!UICONTROL Utiliser Cloud Manager Edge Delivery Services]** comme **[!UICONTROL Bientôt disponible]** et n’autorise pas la sélection. Utilisez l’option manuelle widget-repository .

## Saisir les détails de l’application {#app-details}

La dernière étape de l’assistant est **[!UICONTROL Détails de l’application]**.

1. Saisissez le **[!UICONTROL nom de l&#39;application LLM]**. Utilisez un nom qui identifie la marque ou l&#39;expérience, tel que *Café Frescopa*.
2. Sous **[!UICONTROL Qui peut gérer cette application ?]**, le **[!UICONTROL programme AEM]** est le programme de votre référentiel d’action. Il ne peut pas être modifié ici.
3. Sous **[!UICONTROL Environnement AEM]**, sélectionnez l’environnement auquel l’application appartient. L’application hérite des autorisations de cet environnement : les personnes peuvent gérer l’application si elles sont répertoriées sous **[!UICONTROL Utilisateurs]** dans le profil **Administrateurs AEM** pour la création ou la publication de cet environnement, et disposent également du rôle **Développeur** et de l’accès [!DNL App Builder] dans votre organisation. Seuls les environnements répondant à ces exigences sont répertoriés. Voir [Autorisations de création et de gestion des applications](/help/guides/permissions.md).
4. Dans la région de données **[!UICONTROL Informations sur l’application]**, choisissez **[!UICONTROL États-Unis (US)]** ou **[!UICONTROL Europe (UE)]**.
5. Sélectionnez **[!UICONTROL Créer Une Application]**.

>[!IMPORTANT]
>
>Le programme AEM, l’environnement AEM et la région de données Informations sur l’application ne peuvent pas être modifiés une fois l’application créée. La région détermine l’emplacement de stockage des données Application Insights de l’application.

La liaison de l’application ne change rien dans votre programme ou environnement AEM.

Si aucun programme AEM n’est disponible, demandez l’accès à votre administrateur. Si le chargement des programmes échoue, sélectionnez **[!UICONTROL Réessayer de charger les programmes]**. Si aucun environnement n’est éligible, demandez à vos administrateurs l’accès manquant décrit dans [Autorisations de création et de gestion d’applications](/help/guides/permissions.md#own-repositories).

L’assistant ouvre la page de l’application après sa création. La création de l’application ne lance **pas** la génération d’actions ; démarrez-la à partir de la page de l’application.

Pour vérifier les référentiels ultérieurement, ouvrez les **[!UICONTROL Paramètres]** de l’application. La section **[!UICONTROL Référentiel]** affiche le programme et le nom de chaque référentiel et, pour un référentiel de widget qui utilise Apporter votre propre Git, son site EDS et son origine. Les référentiels ne peuvent pas être modifiés une fois l’application créée.

![Paramètres d&#39;application : section Référentiel avec les référentiels standard et Edge Delivery Services, y compris le site lié et l&#39;origine](/help/assets/guide-infrastructure/settings-repositories.png)

Les applications créées précédemment avec l’application Adobe LLM Apps [!DNL GitHub] continuent à fonctionner avec leurs référentiels existants.

## Étapes suivantes

- **Application Playground :** [testez-la](#use-the-playground) avec le lien de test, puis [personnalisez les gestionnaires](/help/guides/customize-handler.md) et [widgets](/help/guides/widgets.md).
- **Application avec vos propres référentiels :** continuez avec [Création d’actions](/help/guides/creating-actions.md) pour analyser un site web ou créer des actions vous-même.

Pour connaître la relation entre les métadonnées d&#39;action, les gestionnaires, les widgets et le serveur MCP déployé, consultez [Comment une application est connectée ensemble](/help/guides/app-architecture.md).
