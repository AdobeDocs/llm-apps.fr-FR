---
title: Autorisations pour créer et gérer des applications
description: Identifiez les autorisations Cloud Manager, Admin Console et AEM dont vous avez besoin pour créer et modifier une application Adobe LLM et comment une application les hérite de son environnement AEM.
source-git-commit: 8c5a0bafe724eba654d9104877c949ad9263904e
workflow-type: tm+mt
source-wordcount: '875'
ht-degree: 0%
---

# Autorisations pour créer et gérer des applications {#permissions}

>[!IMPORTANT]
>
>Les applications LLM sont disponibles pour tous les clients AEM Sites Cloud Service afin qu’ils puissent développer et gérer leurs propres applications. Une fois le comptage commencé, chaque appel d’application est comptabilisé dans les demandes de contenu AEM Sites du client. Adobe annoncera le taux de contrôle et la date de début avant que le contrôle ne prenne effet.

**Dans ce guide :** Découvrez les autorisations dont vous avez besoin pour créer et modifier une application, comment les obtenir et comment lier une ancienne application à un environnement AEM.

Chaque application disposant de vos propres référentiels est liée à un programme AEM et à un environnement AEM. [!DNL LLM Apps] ne dispose pas de ses propres rôles utilisateur : il hérite de qui peut gérer l’application à partir de ce programme et de cet environnement, ainsi qu’à partir de votre organisation Adobe dans Admin Console.

Vous choisissez le programme et l&#39;environnement à la dernière étape de l&#39;assistant de création d&#39;application, sous **[!UICONTROL Qui peut gérer cette application ?]**. Voir [Saisir les détails de l’application](/help/guides/create-app.md#app-details). La liaison de l’application ne change rien dans votre programme ou environnement AEM. [!DNL LLM Apps] utilise le lien uniquement pour décider qui peut gérer l&#39;application.

![Création de votre application LLM : les détails de l&#39;application avec un programme AEM et un environnement AEM sélectionnés (noms masqués) sous Qui peut gérer cette application ?, en rouge](/help/assets/guide-infrastructure/playground-app-details.png)

Le programme et l’environnement ne peuvent pas être modifiés une fois l’application créée.

## Applications de terrain de jeu {#playground-apps}

Les applications Playground, que Adobe héberge, n’ont pas besoin des exigences ci-dessous. Vous sélectionnez toujours un programme et un environnement AEM lors de leur création, et vous pouvez sélectionner n’importe quel environnement accessible. Voir [Créer une application Playground](/help/guides/create-app.md#playground).

## Applications avec vos propres référentiels {#own-repositories}

Pour créer une application ou apporter **n’importe quelle modification** à une application existante, vous devez disposer des trois éléments suivants dans l’organisation Adobe à laquelle vous êtes connecté. Les modifications incluent la modification, le déploiement et la suppression de l’application, ainsi que la modification de ses actions, variables, collaborateurs, envoi ou code. Les administrateurs de l’Admin Console de votre entreprise accordent cet accès.

1. **Administrateurs AEM dans l’environnement de l’application.** Vous devez être répertorié sous **Utilisateurs** dans le profil de produit Administrateurs AEM pour le niveau Auteur ou Publication de l’environnement sélectionné pour l’application, et pouvoir accéder à son programme dans [!DNL Cloud Manager]. Le programme doit inclure AEM Sites ou [!DNL Edge Delivery Services]. Être répertorié sous les **administrateurs** du profil ne compte pas, pas plus que l’appartenance à un autre environnement du même programme.
1. **Le rôle de développeur** sur tout profil de produit de votre organisation. Il ne doit pas nécessairement s&#39;agir d&#39;un profil [!DNL App Builder]. Être un utilisateur ou une administratrice d’un profil de produit, sans le rôle de développeur, n’est pas pris en compte.
1. **Un droit [!DNL App Builder] actif** dans votre organisation. Les administrateurs l’accordent généralement en vous ajoutant en tant qu’utilisateur sur un profil de produit [!DNL Adobe Developer App Builder].

### Obtenir l’accès {#grant-access}

Demandez à votre administrateur les exigences qui vous manquent.

Une fois votre accès mis à jour, rechargez [!DNL LLM Apps]. Les modifications apportées aux autorisations d’AEM peuvent ne pas s’appliquer immédiatement ; si l’application est toujours en lecture seule, patientez quelques minutes et rechargez-la.

## Choisir un environnement lors de la création d’une application {#choose-environment}

La liste **[!UICONTROL Environnement AEM]** de l’assistant de création d’application affiche uniquement les environnements où vous répondez aux trois exigences. Si aucun environnement n’est répertorié, l’assistant indique qu’aucun environnement n’est éligible. Demandez à vos administrateurs l’accès manquant, puis réessayez.

Pour une application disposant de vos propres référentiels, le programme AEM est le programme de votre référentiel d’action. Elle ne peut pas être modifiée à la dernière étape.

## Applications en lecture seule {#read-only}

Si vous pouvez ouvrir une application, mais qu’il vous manque une exigence, l’application est en lecture seule. La page de l’application affiche une balise **[!UICONTROL Lecture seule]** et les boutons qui modifient l’application ne sont pas disponibles. Pointez ou mettez le focus sur un bouton pour en connaître la raison.

Select de la balise **[!UICONTROL Lecture seule]** pour ouvrir les **[!UICONTROL Détails d&#39;accès]**. Il répertorie les exigences manquantes. Envoyez la liste à votre administrateur, puis rechargez la page une fois votre accès mis à jour.

Si **[!UICONTROL Nous n&#39;avons pas pu vérifier votre accès.]** apparaît à la place, la vérification d’accès a échoué, pas vos autorisations. Actualisez la page pour réessayer.

## Liaison d’une application existante à un environnement AEM {#link-existing-app}

Les applications comportant vos propres référentiels qui ont été créées avant cette exigence peuvent ne pas être liées à un environnement AEM, et certaines ne sont pas non plus liées à un programme. Personne ne peut modifier une telle application tant qu&#39;elle n&#39;est pas liée. Dans la liste des applications, ces applications affichent **[!UICONTROL Environnement requis]** ou **[!UICONTROL Programme et environnement requis]**. Lorsque vous en ouvrez une, la page de l’application affiche **[!UICONTROL Lier cette application à un environnement AEM]**.

Ce que vous sélectionnez dépend de ce que l’application possède déjà :

- **L&#39;application a déjà un programme :** le **[!UICONTROL programme AEM]** s&#39;affiche et ne peut pas être modifié. Select l’**[!UICONTROL environnement AEM]**, puis sélectionnez **[!UICONTROL Lier l’application]**.
- **L’application n’a ni :** sélectionnez le **[!UICONTROL programme AEM]**, puis l’**[!UICONTROL environnement AEM]**, puis sélectionnez **[!UICONTROL Lier l’application]**.

Seuls les environnements où vous pouvez lier l’application sont répertoriés. Pour lier une application, vous avez besoin des exigences 1 et 2 pour l’environnement que vous sélectionnez. Vous n&#39;avez pas besoin d&#39;un accès à [!DNL App Builder]. Si vous ne disposez pas du rôle **Développeur**, la bannière le dit au lieu d’afficher les sélecteurs.

La liaison ne change rien dans votre programme ou environnement AEM. Une fois le lien enregistré, il ne peut pas être modifié et les trois exigences s’appliquent à chaque modification de l’application.
