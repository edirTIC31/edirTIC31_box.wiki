# Introduction #

Le 16 juin, c'était l'ouverture de Rio Loco 2015. La [Minibox](https://github.com/edirTIC31/edirTIC31_box/wiki/Prototypes-de-box-télécom) était déployée au niveau du PSA (Poste de Secours Avancé) du cours Dillon (voir le [RETEX main courante](https://github.com/edirTIC31/edirTIC31_main_courante/wiki/Rio-Loco-2015-:-retour-sur-expérience) pour une description du dispositif). 

Les objectifs de cette expérience étaient de :
* Valider l'utilisation de réseaux wifi existants pour accéder à Internet via la Minibox
* Etablir une ligne téléphonique VoIP pour appeler le PC à partir du PSA si nécessaire (Tel VoIP -> backhaul Wifi -> Internet -> opérateur SIP -> RTC -> PC Rio Loco).

# Déploiement de la Minibox #

PSA Cours Dillon et PC sont distants de 160 m. L'accès Internet de la Minibox était implanté au moyen d'un CPE MikroTik Groove 52Hpn et une antenne omnidirectionnelle (9 dBi). Un CPE intégrant une antenne directe (ouverture à 60° sur le plan horizontal avec un gain à 9 dBi) a également été testé. 

Dans les deux cas, la conclusion est identique : échec. Le rapport signal à bruit est insuffisant (rarement > 15 dB) meme si on voit bien passer les balises des différents SSID. Il faut dire aussi que l'endroit est "hostile" radio-électriquement parlant : une trentaine de réseaux Wifi cohabitent sur la bande 2.4 GHz (sans parler des régies scenes, sound systems etc.). De temps en temps il était possible de s'associer à un réseau mais jamais de manière stable.

# Conclusions et perspectives #

## Conclusions

La première conclusion, c'est que l'utilisation d'un réseau Wifi "d'opportunité" pour se connecter à Internet est illusoire et ne fournit pas de garantie suffisante. L'utilisation d'un _backhaul_ Wifi ne s'envisage que dans un cadre privatif (un environnement controlé p.ex. en termes de nombre d'utilisateurs) ou un lien point à point (type FH en Wifi). 

La seconde conclusion, c'est que le déploiement de la Minibox est relativement aisé ainsi que l'usage du CPE Mikrotik Groove pour la recherche de réseaux Wifi disponibles. L'interface _Webfig_ de Mikrotik fournit un scanner de réseaux existants et des informations utiles telles que le rapport signal à bruit, l'ouverture ou non du réseau. L'interface est également facilement utilisable depuis un smartphone.

## Perspectives

Les essais sur le DPS Rio Loco 2015 amènent les perspectives suivantes :

* L'accès satellite prend la place de #1 des technologies d'accès. Mais dans ce cas, il faut également répondre à la contrainte de _line of sight_ qui impliquera peut être de déployer le satellite à un point A et la micro-/mini-/maxibox à un point B séparé de quelques dizaines de mètres. L'utilisation de FH utilisant du Wifi pour réaliser un pont en point à point est une solution possible (des essais avec des Mikrotik SXT lite5 ont déjà été réalisés). L'alternative consiste à intégrer dans la recherche d'endroit pour monter un PC de DPS ou un CGMS la nécessité de disposer d'un accès Internet privatif en filaire ou Wifi ...  

* La configuration du DPS Rio Loco 2015 avec un PC et des postes de secours distants amène une autre réflexion sur la possibilité d'utiliser les Micro-/Minibox comme terminaux d'une architecture en étoile dont le PC serait le centre et fournirait l'accès Internet via une Maxibox. L'avantage de cette solution est de pouvoir également fournir des services en local (=sans accès Internet) tels que la téléphonie VoIP (intercom) et les services web based hébergés par la Maxibox (p.ex. main courante etc.). Concrètement, cela veut dire d'avoir plusieurs profils de configuration sur les box que l'on peut charger en fonction de la situation.