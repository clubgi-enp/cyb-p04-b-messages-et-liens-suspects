# Analyseur de messages et liens suspects

« Votre compte sera bloqué dans une heure, cliquez ici. » Beaucoup de personnes reçoivent ce genre de message, et certaines cliquent parce qu'elles n'ont pas le temps de réfléchir.

Nous construisons un outil qui prend ce temps à leur place. On y colle un message ou un lien, et il relève ce qui doit alerter : l'urgence, une adresse raccourcie, un code demandé. Il donne un score et explique chaque point, pour que la personne sache reconnaître le prochain message toute seule.

Ce projet est mené par le groupe B de la section Cybersécurité du [Club Génie Informatique](https://github.com/clubgi-enp), à l'ENP Campus Lomé. Les groupes [A](https://github.com/clubgi-enp/cyb-p04-a-messages-et-liens-suspects) et [C](https://github.com/clubgi-enp/cyb-p04-c-messages-et-liens-suspects) travaillent sur le même sujet, chacun à sa manière. Nous avons commencé le 19 décembre 2026 et nous présentons le projet au jury le samedi 9 janvier 2027.

## Comment nous travaillons

L'analyse se fait sur l'ordinateur de l'utilisateur. Les messages qui nous servent d'exemples sont anonymisés : aucun nom et aucun numéro n'apparaît dans ce dépôt. Un score n'est pas une preuve, c'est une aide pour décider.

Devant le jury, nous passerons un message frauduleux, puis un message ordinaire, et nous comparerons les deux scores.

## Mise en ligne

L'outil s'utilise d'abord sur son propre ordinateur. S'il est écrit en HTML et JavaScript, il peut aussi être publié avec GitHub Pages, car l'analyse se fait dans le navigateur et le message ne part nulle part. Les étapes sont dans le [guide de mise en ligne](https://github.com/clubgi-enp/.github/blob/main/guides/mise-en-ligne.md).

## L'équipe

| Partie du projet | Membre | Pour le | Fichiers |
|:--|:--|:--|:--|
| Collecte et anonymisation des exemples | | | |
| Règles et calcul du score | | | |
| Page qui explique le score | | | |
| Essais et présentation | | | |

Chacun signe avec son prénom ou un pseudo. Les membres qui débutent confient leur travail au chef de projet ou au tuteur, qui le dépose à leur nom.

## Dans ce dépôt

- `recherche` : ce que nous avons lu et compris
- `travail` : ce que nous fabriquons
- `livrables` : ce que nous présentons au jury
- [`context.md`](context.md) : nos décisions et la suite, pour ceux qui reprendront le projet

## Récupérer le projet

```bash
git clone https://github.com/clubgi-enp/cyb-p04-b-messages-et-liens-suspects.git
```

Pour déposer un travail, avec ou sans Git, tout est dans le [guide des membres](https://github.com/clubgi-enp/.github/blob/main/guides/membres.md).
