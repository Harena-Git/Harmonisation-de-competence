# Harmonisation-de-competence

Dans Git, main, develop, release et feature sont des conventions de nommage (surtout popularisées par Git Flow) qui séparent le code en production, l'intégration en cours, la préparation de version et le travail isolé. Pour comparer les modèles sur le terrain, vous pouvez consulter le guide de maîtrise des branches Git sur DEV Community. [1] (https://dev.to/trinitezinsou/maitriser-la-gestion-des-branches-avec-git-3ikh), [2] (https://grafikart.fr/tutoriels/git-flow-742), [3] (https://www.youtube.com/watch?v=3roD2h_akvQ)

Rôle de chaque branche

• main (ex-master) : la branche de production. Elle contient l'historique stable et les versions déployées (souvent marquées par des tags). On n'y code pas directement. [1] (https://grafikart.fr/tutoriels/git-flow-742), [2] (https://dev.to/trinitezinsou/maitriser-la-gestion-des-branches-avec-git-3ikh), [3] (https://www.youtube.com/shorts/qvrHP0Ic-Do), [4] (https://www.youtube.com/watch?v=3roD2h_akvQ)
• develop : la branche d'intégration. Elle rassemble le travail terminé de l'équipe pour la prochaine version. [1] (https://dev.to/trinitezinsou/maitriser-la-gestion-des-branches-avec-git-3ikh), [2] (https://grafikart.fr/tutoriels/git-flow-742), [3] (https://www.youtube.com/watch?v=3roD2h_akvQ)
• release (ex. release/1.2.0) : une branche temporaire créée depuis develop pour stabiliser une version (derniers tests, corrections mineures, numéros de version, doc) pendant que l'équipe continue d'ajouter des choses ailleurs. Une fois prête, elle part vers main (et est re-fusionnée dans develop). [1] (https://dev.to/trinitezinsou/maitriser-la-gestion-des-branches-avec-git-3ikh), [2] (https://grafikart.fr/tutoriels/git-flow-742), [3] (https://fr.w3docs.com/learn-git/gitflow-workflow), [4] (https://www.youtube.com/watch?v=3roD2h_akvQ)
• feature (ex. feature/auth-jwt) : une branche courte et isolée pour une fonctionnalité. En Git Flow, elle part de develop et y revient une fois validée ; dans des workflows plus légers, elle part directement de main. [1] (https://www.stephane-robert.info/docs/devops/delivery/trunk-based-development/), [2] (https://dev.to/trinitezinsou/maitriser-la-gestion-des-branches-avec-git-3ikh), [3] (https://wingify.com/fr/blog/gestion-de-branches-git/), [4] (https://grafikart.fr/tutoriels/git-flow-742), [5] (https://www.youtube.com/watch?v=3roD2h_akvQ)
• hotfix/* : bug urgent en production → part de main.
• bugfix/* (ou fix/*) : bug trouvé pendant le développement (pas encore en prod) → part de develop (ou release/*).
Flux rapide (version Git Flow)

Afficher le code
Télécharger le diagramme au format SVG

Nuance pratique

Tout le monde n'a pas besoin des quatre : sur des apps web déployées en continu, des approches comme GitHub Flow gardent surtout main et des branches feature/* (sans develop ni release), comme le résume l'aperçu sur le Trunk-Based Development et les modèles de branches Git. [1] (https://wingify.com/fr/blog/gestion-de-branches-git/), [2] (https://www.stephane-robert.info/docs/devops/delivery/trunk-based-development/)
Si vous me précisez :
• La taille de l'équipe et le rythme de mise en prod (continu ou versions numérotées)
• Votre outil d'hébergement (GitHub, GitLab, etc.)
Je pourrai vous dire quel modèle garder et quelles règles de protection de branches poser.
