# MCD
![MCD](https://raw.githubusercontent.com/dorianlxh/footballeurs/master/MCD-MLD/mcd.jpg)

## Personne
Cette entité regroupe toutes les personnes, joueurs, entraineur etc.

## Poste
Regroupe les différents postes (Milieu défensif central, ailier gauche...) du terrain sur lesquelles une personne peut jouer

## Pays
Regroupe les pays

## Titre
Regroupe les titres personnels qu'un joueur peut gagner dans sa carrière

## Transfert
Entité permettant de faire une relation ternaire entre l'entité personne et club. Elle regroupe les transferts de personne vers les clubs en indiquant la date du transfert ainsi que le montant de ce dernier. Cette entité sert d'historique.

## Centre de formation
Cette entité regroupe les centres de formation. Ils appartiennent à un club et des joueurs ont pu y être formé

## Clubs
Regroupe les clubs, les équipes

## Championnat
Regroupe les différentes ligues dans lesquelles les clubs peuvent jouer

## Stade
Regroupe les stades. Un stade peut appartenir à plusieurs clubs mais un club n'a qu'un stade. Cette exception, bien que rare, existe dans le cas de l'AC Milan et de l'Inter Milan.

## Matchs
Regroupe différents matchs. Entité liée aux entités club, championnat, stade et goal.

## Goal
Cette entité permet de répertorié les goals marqués par une personne et durant quel match.
