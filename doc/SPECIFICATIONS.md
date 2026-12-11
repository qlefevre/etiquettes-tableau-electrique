# Étiquettes pour tableau électrique — spécifications

Référence commune pour suivre les demandes d'ajout dans les issues : chaque ajout (couleur, logo, application, emplacement…) se fait dans les listes ci-dessous **et** dans `index.html`.

## 1. Objectif

Générer et imprimer, depuis un simple navigateur, les étiquettes d'un tableau électrique domestique :

- une étiquette par rangée, découpée en modules (1 module = 1,8 cm, largeur d'un disjoncteur standard) ;
- pour chaque module : un logo, une application (ce que protège le disjoncteur) et un emplacement (pièce, zone) sur un bandeau de couleur ;
- sauvegarde **sans compte ni serveur** : tout le tableau est stocké dans l'URL (lien permanent) ;
- impression directe au format réel (Ctrl+P), compatible Chrome et Firefox.

## 2. Technologies

| Élément | Choix | Remarque |
|---|---|---|
| Hébergement | GitHub Pages | site statique, aucun serveur |
| Page | un seul fichier `index.html` | HTML, CSS et JavaScript dans le même fichier |
| Framework | Vue 3.5.13 (CDN) | `vue.global.prod.js`, sans étape de build |
| Style | Bootstrap 5.2.3 + Bootstrap Icons 1.10.3 (CDN) | modale d'édition, boutons, grille |
| Police | Roboto (Google Fonts) | texte des étiquettes |
| Logos | PNG dans `img/` | nom du fichier = identifiant du logo |
| Sauvegarde | lien permanent `?json&format=…&data=…` | JSON encodé par `encodeURIComponent` |
| Impression | CSS `@media print` + `print-color-adjust: exact` | dimensions en cm, couleurs de fond forcées |
| Statistiques | GoatCounter (`etiquettes-tableau.goatcounter.com`) | sans cookie, ordre de grandeur des visites |

Principe : rester simple, sans dépendance npm ni build ; toute nouvelle bibliothèque est à discuter dans une issue.

## 3. Modèle de données

Un tableau est une liste de rangées ; une rangée contient des modules. Clés courtes dans le lien permanent :

| Clé lien | Clé code | Contenu | Exemple |
|---|---|---|---|
| `a` | `app` | application (texte libre ou valeur de la liste) | `"Four"` |
| `i` | `img` | logo, omis s'il correspond à l'application | `"four"` |
| `l` | `loc` | emplacement, `\n` pour un retour à la ligne | `"Cuisine"` |
| `m` | `mod` | taille en modules, omise si 1 | `2` |
| `c` | `col` | couleur du bandeau, omise si gris | `"bleu"` |

Exemple : `?json&format=3cm&data=[{"modules":[{"a":"Interrupteur différentiel","m":2},{"a":"Four","l":"Cuisine"}]}]`

Une rangée compte **13 ou 18 modules** (choix « Modules par rangée », paramètre `&modules=13|18` du lien permanent, 13 par défaut) ; elle est complétée par des modules vides.

Une page A4 paysage (29,7 cm) ne peut pas contenir 18 modules (32,4 cm) : une rangée de plus de 13 modules est affichée et imprimée en 2 bandes, les 13 premiers modules puis la suite, à coller bout à bout.

Le paramètre `data` reste toujours le dernier du lien (relecture des anciens liens non encodés).

## 4. Inventaires

### 4.1 Formats d'étiquette

| Valeur | Libellé | Hauteur imprimée (logo / application / emplacement) |
|---|---|---|
| `3cm` | 3cm | 1 cm / 0,7 cm / 1,3 cm |
| `3cm-app` | 3cm (application) | 1,8 cm / 1,2 cm / bandeau masqué (donc sans couleur) |
| `5cm` | 5cm | 1,8 cm / 1 cm / 2,2 cm |

### 4.2 Tailles de module

| Taille | Largeur | Usage courant |
|---|---|---|
| 1 | 1,8 cm | disjoncteur divisionnaire (défaut) |
| 2 | 3,6 cm | interrupteur différentiel, parafoudre |
| 3 | 5,4 cm | contacteur, télérupteur large |
| 4 | 7,2 cm | interrupteur différentiel tétrapolaire |
| 5 | 9 cm | — |
| 6 | 10,8 cm | — |

Choix dans la modale par 6 boutons (1 à 6).

### 4.3 Couleurs du bandeau d'emplacement

| Valeur | Libellé | Code |
|---|---|---|
| *(vide)* | (par défaut) | `#666666` gris |
| `bleu` | Bleu | `#186b9c` |
| `ocre` | Ocre | `#e49d21` |
| `violet` | Violet | `#772581` |
| `rouge` | Rouge | `#cc0000` |
| `vert` | Vert | `#2F8125` |
| `orange` | Orange | `#ff7100` |
| `marron` | Marron | `#9C4918` |
| `bleuvert` | Bleu vert | `#2dacb7` |

Texte du bandeau : blanc, gras. Ajout d'une couleur : classe CSS `.emplacement-<valeur>` + option dans la liste « Couleur module ».

### 4.4 Applications et logo associé

| Application | Logo (`img/<logo>.png`) |
|---|---|
| *(espace)* | `none` |
| Prise de courant | `prise` |
| Prise de courant *(avec espace final)* | `prise-terre` |
| Éclairage | `eclairage` |
| Télérupteur | `eclairage` |
| Chaudière | `chaudiere` |
| Lave linge | `lave-linge` |
| Sèche linge | `seche-linge` |
| Lave vaisselle | `lave-vaisselle` |
| Four | `four` |
| Micro ondes | `micro-ondes` |
| Plaque de cuisson | `plaque-cuisson` |
| Hotte | `hotte` |
| Sonnerie | `sonnerie` |
| Interrupteur différentiel | `interrupteur-differentiel` |
| Interphone | `interphone` |
| VMC | `vmc` |
| Disjoncteur | `disjoncteur` |
| Radiateur | `radiateur` |
| Sèche serviette | `radiateur` (provisoire, logo dédié à trouver) |
| Climatiseur | `climatiseur` |
| Pompe à chaleur | `climatiseur` (provisoire, logo dédié à trouver) |
| Chauffe eau | `chauffe-eau` |
| Contacteur HP/HC | `contacteur-hphc` |
| Chargeur de voiture | `chargeur-voiture` |
| Volets | `volets` |
| Store | `volets` (provisoire) |
| Réfrigérateur | `refrigerateur` |
| Congélateur | `congelateur` |
| Parafoudre | `parafoudre` |
| Smart Home | `smart-home` |
| Domotique | `smart-home` |
| Prise extérieure | `prise-terre` |
| Éclairage extérieur | `eclairage` |
| Volet piscine | `volets` (provisoire) |

35 applications. L'application reste modifiable en texte libre ; le logo peut être changé indépendamment (clic sur le logo). Ajout : entrée dans `applications` (`index.html`) + PNG dans `img/`.

### 4.5 Logos disponibles

Utilisés par une application : `chargeur-voiture`, `chaudiere`, `chauffe-eau`, `climatiseur`, `congelateur`, `contacteur-hphc`, `disjoncteur`, `eclairage`, `four`, `hotte`, `interphone`, `interrupteur-differentiel`, `lave-linge`, `lave-vaisselle`, `micro-ondes`, `none`, `parafoudre`, `plaque-cuisson`, `prise`, `prise-terre`, `radiateur`, `refrigerateur`, `seche-linge`, `smart-home`, `sonnerie`, `vmc`, `volets` (27).

Présents dans `img/` mais non proposés : `contacteur-jour-nuit`, `contacteur-jour-nuit2`, `refrigerateur2`, `empty`.

Images du site (hors étiquettes) : `electric-panel-64`, `wrench-adjustable-circle` (favicon), `frangin`, `logo-frc`, `logo-icm`, photos de tableaux (`.jpg`, `.webp`).

### 4.6 Emplacements proposés

*(vide)*, Atelier, Buanderie, Bureau, Cave, Cellier, Chambre, Couloir, Cuisine, Entrée, Extérieur, Garage, Grenier, Salle à manger, Salle de bain, Salon, WC (16 + vide).

Texte libre possible ; seul le HTML `<span class='font-8'>…</span>` (police réduite) est conservé, le reste est échappé.

## 5. Suivi des demandes

| Issue | Demande | État |
|---|---|---|
| #1 | Couleur par module | fait (§ 4.3), impression des couleurs OK |
| #3 | Icônes Radiateur, Climatisation, Chauffe-eau, Contacteur HP/HC | fait (§ 4.4) : Radiateur, Climatiseur, Chauffe eau, Contacteur HP/HC ; rien ne manque, issue à fermer |
| #4 | Chargeur de voiture, Volets, prise avec terre | fait (§ 4.4) : Chargeur de voiture, Volets, Prise de courant (logo `prise-terre`) |
| #4 | Sèche-serviettes | fait (§ 4.4) : « Sèche serviette », logo `radiateur` provisoire ; **à faire : trouver un logo dédié `seche-serviette.png`** |
| #4 | Portail | manquant : application et logo `portail.png` à créer (§ 4.4, § 4.5) |
| #5 | Ajout de couleurs | à préciser : 8 couleurs existent (§ 4.3), demander lesquelles manquent |
| #5 | Portail | doublon de #4 |
| #5 | Porte de garage | manquant : application et logo `porte-garage.png` à créer (§ 4.4, § 4.5) |
| #5 | Réfrigérateur | fait (§ 4.4) : « Réfrigérateur » |
| #5 | Matériel informatique (switch RJ45, Raspberry Pi) | manquant : application « Informatique » et logo `informatique.png` à créer (§ 4.4, § 4.5) |
| #6 | Congélateur, Réfrigérateur | fait (§ 4.4) |
| #6 | Modules de communication (NF C 15-100) | manquant, à préciser avec l'auteur : application « Coffret de communication » (circuit dédié au tableau de communication), à traiter avec le logo informatique de #5 (§ 4.4, § 4.5) |
| #7 | Parafoudre | fait (§ 4.4) |
| #7 | Panneau solaire / production solaire | manquant : application « Production solaire » et logo `solaire.png` à créer, couvre aussi le compteur solaire de #9 (§ 4.4, § 4.5) |
| #7 | Pompe à chaleur | fait (§ 4.4) : « Pompe à chaleur », logo `climatiseur` provisoire ; **à faire : trouver un logo dédié `pompe-chaleur.png`** |
| #7 | Porte de garage | doublon de #5 |
| #7 | Store extérieur | fait (§ 4.4) : « Store », logo `volets` provisoire |
| #7 | Équipement informatique | doublon de #5 |
| #7 | Piscine | manquant : application « Piscine » et logo `piscine.png` à créer (§ 4.4, § 4.5) |
| #8 | Rangées de 18 modules (Schneider Resi9, Hager, Legrand) | fait (§ 3) : choix 13 / 18 modules par rangée, paramètre `modules` du lien permanent, rangée de 18 imprimée en 2 bandes (13 + 5) à coller bout à bout |
| #8 | Couleur des icônes et du texte | à étudier (§ 4.3) |
| #10 | Lien permanent tronqué (« & » non encodé dans « Ateliers 1&2 ») | corrigé par #9 : le lien d'origine se relit en entier |
| #10 | Tableau de 4 rangées de 18 modules | fait par #8 |
| #10 | Import / export JSON (suggestion d'une PR) | à étudier : bouton pour enregistrer et recharger un fichier `.json`, en plus du lien permanent |
| #11 | Format 3 cm imprimé plus haut que 3 cm | corrigé : en impression 3 cm, logo limité à 0,8 cm, application et emplacement en 8 pt interligne 1,1 ; tient en 3 cm jusqu'à 2 lignes d'application et 4 lignes d'emplacement (au-delà, la ligne grandit) ; hauteur 2,8 cm (Schneider) non retenue |
| #13 | Pictogrammes non imprimés (macOS, Safari probable, format 3 cm) | corrigé sans test sur Mac : `filter: opacity(0.7)` des logos remplacé par `opacity: 0.7`, mieux restitué à l'impression ; auteur au compte supprimé, issue fermée |
| #9 | « & » dans le lien permanent | corrigé, anciens liens relus |
| #9 | Pictos domotique (Tydom, Tahoma), compteur solaire | à étudier (§ 4.4) |
| #9 | Emplacements vides sans grisage | à étudier (§ 4.3) |
| #9 | Nom du tableau | à étudier |
| #14 | Domotique, Prise extérieure, Lumière extérieure, Volet piscine | fait (§ 4.4) : « Domotique » (`smart-home`), « Prise extérieure » (`prise-terre`), « Éclairage extérieur » (`eclairage`), « Volet piscine » (`volets` provisoire) |
| #14 | PAC intérieure, PAC extérieure | « Pompe à chaleur » existe (texte libre pour préciser) ; logos `pompe-chaleur` (unité extérieure) et `pac-interieure` à créer (§ 6) |
| #14 | Piscine, Portail / Porte de garage, Tableau de communication | doublons de #7, #4/#5, #6 (§ 6) |
| #14 | Pompe (piscine), Caméra, Cinéma (TV, projecteur) | manquants : applications et logos `pompe`, `camera`, `tv` à créer (§ 6) |
| #15 | Panneaux photovoltaïques (disjoncteur de la production solaire) | doublon de #7 et #9 : logo `solaire` à créer en priorité (§ 6) |

Pour chaque nouvelle demande : ajouter une ligne ici et indiquer la section concernée.

## 6. Lot de logos à créer

Plusieurs issues attendent le même travail : dessiner de nouveaux logos. Les regrouper en un seul lot permet de répondre à toutes à la fois.

Le lot complet compte 12 logos. Ils répondent à toutes les demandes ouvertes (#4, #5, #6, #7, #9, #11, #14, #15) :

| Logo à créer | Application(s) | Issues | Remplacement provisoire |
|---|---|---|---|
| `portail.png` | Portail | #4, #5, #14 | aucun |
| `porte-garage.png` | Porte de garage | #5, #7, #14 | aucun |
| `informatique.png` | Informatique, Coffret / Tableau de communication (switch, box, ordinateur) | #5, #6, #7, #11, #14 | aucun |
| `solaire.png` | Production solaire (panneaux photovoltaïques, compteur) | #7, #9, #15 | aucun |
| `piscine.png` | Piscine (départ vers un tableau dédié) | #7, #14 | aucun |
| `pompe.png` | Pompe (piscine, relevage, forage) | #14 | aucun |
| `camera.png` | Caméra | #14 | aucun |
| `tv.png` | TV, Cinéma (téléviseur, projecteur) | #11, #14 | aucun |
| `pompe-chaleur.png` | Pompe à chaleur, PAC extérieure | #7, #14 | `climatiseur` |
| `pac-interieure.png` | PAC intérieure (module hydraulique type Altherma) | #14 | `climatiseur` / `chauffe-eau` |
| `seche-serviette.png` | Sèche serviette | #4 | `radiateur` |
| `volet-piscine.png` | Volet piscine | #14 | `volets` |

Priorité suggérée : les logos demandés par plusieurs issues (`portail`, `porte-garage`, `informatique`, `piscine`, `pompe-chaleur`, `tv`, `solaire`). Le logo `volet-piscine` est le moins utile, car `volets` convient déjà.

Déjà couverts sans nouveau logo : boîtiers domotiques (Tydom, Tahoma, #9) et « Domotique » (#14) par `smart-home`. Prise et éclairage extérieurs (#14) utilisent `prise-terre` et `eclairage`.

Contraintes pour chaque logo : PNG 50 × 50 px avec transparence (RGBA), au style des logos existants de `img/`, nom en minuscules avec tirets, puis une entrée dans `applications` (`index.html`) et une ligne au § 4.4.

## 7. Pistes issues des forks

Revue des 20 forks du dépôt (décembre 2026) : 17 n'ont aucun commit propre. Les 3 autres apportent les pistes ci-dessous.

**Logos du fork xuoja-acc** (`img/` de `xuoja-acc/etiquettes-tableau-electrique`, PNG 50 × 50 px, trait noir, même style que les logos existants). **Avant toute reprise, vérifier leur origine et leur licence** (pack d'icônes à attribution ?) auprès de l'auteur.

| Logo du fork | Usage proposé | Issues |
|---|---|---|
| `portegarage.png` | logo `porte-garage` | #5, #7, #14 |
| `tableauelec.png` | nouvelle application « Tableau divisionnaire » (départ vers un tableau secondaire : piscine, garage) | #6, #14 |
| `alarm.png` | nouvelle application « Alarme » | — |
| `radiateur.png` (ondes de chaleur) | réserve : « Chauffage » ou « Plancher chauffant » | — |
| `pompeachaleur.png` | non retenu : climatiseur sans flocon, ne remplace pas un vrai logo PAC | — |
| `chauffeeau.png`, `refrigerateur.png` | non retenus : variantes de logos existants | — |

**Autres idées**

- **5 rangées par page en 3 cm** (fork oryxr) : le saut de page se fait toutes les 3 rangées (`idxRg%3`). En 3 cm, 5 rangées tiennent sur un A4 paysage : rendre le saut dépendant du format, à vérifier en mode 18 modules (2 bandes par rangée).
- **Application « Interrupteur différentiel disjoncteur »** (fork oliiivier) : protection de 3 modules d'une borne de recharge.
- **Application « Délesteur / fils pilotes »** (fork oliiivier, saisie avec un disjoncteur) : à prévoir.
- **Bonnes pratiques de couleur** (fork oliiivier, cf. #8, #11) : ocre pour les interrupteurs différentiels, bleu pour les circuits connectés, rouge pour le solaire. À proposer sous forme de conseils dans le mode d'emploi.
- **Deuxième modèle d'exemple** : le tableau réel d'oliiivier (5 rangées : chauffage, cuisine, piscine, borne, domotique) pourrait inspirer un modèle plus complet dans la section Modèles.
- **Non retenu** : le logo `home+control.png` du fork oliiivier est un logo de marque (Legrand).

## 8. Écarts connus

- « Prise de courant » et « Prise de courant » avec espace final sont deux entrées distinctes (sans terre / avec terre) qui s'affichent pareil dans la liste.
