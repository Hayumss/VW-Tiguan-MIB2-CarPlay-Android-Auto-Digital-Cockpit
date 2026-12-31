<p align="right"><b>Français</b> · <a href="README.en.md">English</a></p>

<h1 align="center">Navigation CarPlay et Android Auto<br>sur le compteur numérique du VW Tiguan (2016-2020)</h1>

<p align="center"><b>Pour le Tiguan d'avant le restylage, MIB2 Standard, écran central 8 pouces</b><br>La carte du téléphone entre les deux ronds, avec les infos moteur, les chronos et un menu tactile</p>

<p align="center"><img src="images/quotidien.png" alt="La carte du téléphone entre les deux ronds du compteur" width="100%"></p>

<p align="center">
  <a href="https://www.paypal.me/callmehayums"><img src="images/soutenir.png" alt="Soutenir le projet avec PayPal" width="520"></a>
  <br><br>
  <a href="https://discord.gg/gAr964KJsX"><img src="images/discord.png" alt="Une question, un problème ? Viens sur le Discord" width="520"></a>
</p>

<p align="center">
  <a href="https://github.com/Hayumss/VW-Tiguan-MIB2-CarPlay-Android-Auto-Digital-Cockpit/releases/download/v2.0-test/RQL-Tiguan-carte-SD-2.0-TEST.zip"><img src="https://img.shields.io/badge/T%C3%A9l%C3%A9charger%20RQL%20Tiguan%202.0%20(essai)-1F6FEB?style=for-the-badge" alt="Télécharger RQL Tiguan 2.0 (essai)"></a>
</p>

<p align="center"><b><a href="docs/installation.md">Installation</a> · <a href="docs/depannage.md">Dépannage</a></b></p>

> [!WARNING]
> **Version d'essai : pas encore testée dans un Tiguan.** Elle est testée sur PC seulement. Installe-la à l'arrêt. Le premier démarrage est un essai : si quelque chose ne va pas, redémarre sans la rendre définitive et l'autoradio doit revenir comme avant.

> [!IMPORTANT]
> **Regarde d'abord ton compteur : il en existe deux sur le Tiguan.** L'année ne suffit pas pour savoir.
>
> | Où sont les jauges de température et d'essence ? | Ton compteur | La version à prendre |
> |---|---|---|
> | **Dans les deux ronds** | 12,3 pouces, les ronds restent toujours affichés | **Celle de cette page** |
> | **En barres, à gauche et à droite, hors de l'écran** | Le même que la Polo | **[La version Polo](https://github.com/Hayumss/VW-Polo-CarPlay-Navigation-Cluster-Virtual-Cockpit)** (pas encore testée dans un Tiguan) |
>
> Avec la mauvaise version, l'affichage est mal placé.

<p align="center"><sub>Images faites sur PC avec le vrai affichage de RQL, dans un compteur dessiné. La carte et les valeurs sont inventées.</sub></p>

## Soutiens le projet

Derrière RQL, il n'y a pas d'entreprise. **Juste une personne passionnée et sa Polo.**

J'adapte RQL à d'autres voitures sur mon temps libre, et je le donne à tout le monde : **pas de pub, pas d'abonnement, rien de bloqué.**

Je ne demande rien en échange. Mais si le projet te plaît, un petit don me touche vraiment et m'aide à continuer. **Chaque don compte.**

<p align="center">
  <a href="https://www.paypal.me/callmehayums"><img src="images/soutenir.png" alt="Soutenir le projet avec PayPal" width="400"></a>
</p>

## Une question, un problème ?

**Viens sur le Discord.** C'est là que je réponds et que j'aide. Dis ta voiture, la version de ton autoradio et ce que tu vois, avec une photo si tu peux.

<p align="center">
  <a href="https://discord.gg/gAr964KJsX"><img src="images/discord.png" alt="Une question, un problème ? Viens sur le Discord" width="400"></a>
</p>

## Pour quelle voiture

| | Il te faut |
|---|---|
| **Voiture** | VW Tiguan d'avant le restylage, environ 2016 à 2020 |
| **Compteur** | Compteur numérique 12,3 pouces (Active Info Display), avec les jauges de température et d'essence dans les deux ronds |
| **Écran central** | 8 pouces |
| **Autoradio** | MIB2 Standard (Technisat), version `P0478T` ou `P0480T` |
| **Navigation** | **Navigation d'origine Volkswagen, obligatoire** |
| **Téléphone** | iPhone (CarPlay) ou Android (Android Auto), avec un câble USB |
| **Carte SD** | 32 Go maximum, FAT32, vide |
| **La première fois** | VCDS, son câble et un PC, pour activer le Green Menu |

**Pas compatible :** MIB3, MIB2 High (écran 9,2 pouces), autoradios Delphi (version qui finit par `D`), compteur à aiguilles.

### Trouver ta version

1. Mets le contact et allume l'autoradio.
2. Garde **MENU** appuyé 10 à 20 secondes, jusqu'à un nouveau menu.
3. Ouvre **Versions du logiciel**.
4. Regarde la fin de la ligne qui commence par `MST2_`. Exemple : `MST2_EU_VW_ZR_P0480T`.

## Ce que RQL affiche

Sur ce compteur, les deux ronds restent toujours affichés. Tout est donc placé entre eux, en gros. Le régime et la vitesse ne sont pas répétés : ils sont déjà dans les ronds.

**Flèches de direction**, avec Plans et Google Maps

<img src="images/fleches.png" alt="Flèche avant un virage" width="100%">

**Run : puissance et chronos**

<img src="images/run.png" alt="Mode Run" width="100%">

<img src="images/courbe.png" alt="Courbe de puissance" width="100%">

**Circuit : rapport et chronos**

<img src="images/circuit.png" alt="Mode Circuit" width="100%">

<details>
<summary><b>Alertes, musique et résumé du trajet</b></summary>
<br>

<img src="images/alerte-boite.png" alt="Alerte boîte chaude" width="100%">

<img src="images/alerte-turbo.png" alt="Alerte turbo chaud" width="100%">

<img src="images/musique.png" alt="Le titre s'affiche quand la musique change" width="100%">

<img src="images/resume.png" alt="Résumé du trajet" width="100%">

</details>

## Où ça en est

- [x] Affichages dessinés pour le compteur à deux ronds
- [x] Testé sur PC
- [x] Version d'essai à télécharger
- [ ] Premier essai dans un Tiguan

Je n'ai pas ce compteur : je roule en Polo. Tu as cette voiture et tu veux aider ? Viens sur **[Discord](https://discord.gg/gAr964KJsX)** avec ta version et une photo de ton compteur.
