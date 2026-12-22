# POE2 Dashboard

Programme Windows gratuit qui suit tes maps dans Path of Exile 2 : currency, kills, gold, expérience, morts, durée, waystones, tablettes, Wombgifts et Hiveblood. Tout s'exporte en Excel.

**[Télécharger la dernière version](https://github.com/ostidpove/poe2-dashboard/releases/latest)** (Windows 10 ou 11)

## Installation

1. Télécharge `POE2-Dashboard.exe` et ouvre-le. Il s'installe tout seul et met une icône sur le bureau.
2. Windows peut afficher « Windows a protégé votre ordinateur », parce que le programme n'est pas signé par un éditeur payant. Clique sur « Informations complémentaires », puis « Exécuter quand même ».
3. Dans PoE, mets l'affichage en **Windowed Fullscreen**.

## La routine

| Quand | Ce que tu fais | Ce que ça lit |
|---|---|---|
| Avant la map | Souris sur la waystone, puis sur chaque tablette, et Ctrl+C | Les mods de la map |
| En entrant dans la map | I, puis F6 | Le départ |
| De retour au hideout, avant d'ouvrir le coffre | I, puis F6 | Le calcul de la map |
| Devant le Genesis Tree | I | Le Hiveblood |

F6 écrit `/kills` dans le clavardage. Les autres « I » ne comptent pas.

## Ce que le programme fait et ne fait pas

- Il lit le journal du jeu (`Client.txt`), une image de l'écran quand tu appuies sur « I », et le texte que tu copies avec Ctrl+C.
- Il ne lit pas la mémoire du jeu, ne modifie aucun fichier du jeu et ne joue pas à ta place.
- Tes données restent sur ton ordinateur. Si tu entres un code de groupe, tes maps terminées sont aussi envoyées à la base du groupe, jamais ton clavardage ni tes captures.
- Les prix viennent de [poe.ninja](https://poe.ninja/poe2/economy), lus une fois l'heure par la base du groupe. Le Currency Exchange officiel sert de secours.

## Mises à jour

Le programme vérifie ici s'il existe une nouvelle version et propose de l'installer. Chaque version est signée, et une version sans la bonne signature est refusée.

## Pour construire

Le code complet est dans `source.zip`, avec chaque version. Il faut Go et Python 3. `sh construire.sh <clé publique> <clé privée> <version>`

Les données d'objets viennent de [repoe-fork](https://github.com/repoe-fork/poe2). La fenêtre utilise [go-webview2](https://github.com/jchv/go-webview2).

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Path of Exile et ses images appartiennent à Grinding Gear Games.
