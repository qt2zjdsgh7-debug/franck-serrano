# Veille hebdomadaire des enchères — Pablo

Mode 2 de Pablo. Déroulé fixe, sources à passer en revue, format du livrable et des alertes, tenue de la watchlist. Les calendriers des maisons changent chaque saison : vérifier les dates sur les sites des maisons à chaque scan.

Dernière révision : 2026-11-15

**Correction du 15 novembre 2026.** Aion ne vend pas, ne distribue pas et ne représente pas le catalogue Zervos ni Cahiers d'Art : aucun contrat n'existe. Ne plus écrire de « conflit d'intérêts déclaré » à ce titre, même si la consigne de lancement le demande encore. Le numéro Zervos d'un lot de Picasso reste cité comme référence de catalogue raisonné.

---

## 1. Ce que la veille surveille

| Objet | Détail |
|---|---|
| **Watchlist priorité 1** | Monet, Pissarro, Paul Cézanne, Picabia, Fernand Léger, Fernand Cormon, Jean Hélion, Sam Szafran (fiches dans `catalogues-raisonnes.md`, § 2) |
| **Watchlist priorité 2** | Artistes des dossiers Aion en cours : Picasso, Chu Teh-Chun, Zao Wou-Ki, Sanyu ; tout artiste ajouté par Franck |
| **Résultats** | Lots des artistes suivis vendus dans la semaine écoulée, toutes places |
| **Catalogues à venir** | Lots des artistes suivis annoncés dans les quatre semaines à venir |
| **Signaux de marché** | Records et replis, taux d'invendus des ventes phares, nouvelles des comités et catalogues raisonnés, expositions institutionnelles, restitutions et litiges, réglementation, rapports de marché, barèmes de frais |
| **Ventes phares** | Ventes du soir de la saison (New York, Londres, Paris, Hong Kong) : résultat global, taux de vente, lots garantis, part des acheteurs asiatiques quand elle est communiquée |

## 2. Calendrier des saisons (repères, à vérifier chaque année)

| Place | Saisons | Maisons | Remarques |
|---|---|---|---|
| New York | Mai (art impressionniste, moderne, XXe siècle) ; novembre | Christie's, Sotheby's, Phillips, Bonhams | Place de référence pour Monet, Pissarro, Léger, Picabia |
| Londres | Février-mars ; juin ; octobre | Christie's, Sotheby's, Phillips, Bonhams | Octobre pendant Frieze |
| Paris | Mars-avril ; juin ; octobre (Art Basel Paris) ; décembre | Christie's, Sotheby's, Artcurial, Drouot (toute l'année), Piasa, Aguttes, Tajan, Millon | Place de référence pour Hélion, Szafran, les artistes chinois de Paris et les successions françaises |
| Hong Kong | Printemps (mars-mai) ; automne (septembre-novembre) | Christie's, Sotheby's, Phillips, Bonhams, Poly HK, Guardian HK | Place de référence pour Zao Wou-Ki, Chu Teh-Chun, Sanyu ; acheteurs asiatiques d'art occidental |
| Pékin | Printemps (mai-juin) ; automne (novembre-décembre) | China Guardian, Poly, Yongle, Holly's | Adjugé et réglé à distinguer |
| Taipei | Printemps (juin) ; automne (décembre) | Ravenel, Zhong Cheng, Kingsley | Historique des artistes chinois de Paris |
| Allemagne, Suisse, Autriche | Juin ; novembre-décembre | Lempertz, Ketterer, Grisebach, Van Ham, Koller, Dorotheum | Provenance germanophone, Léger et Picabia |
| Foires (contexte) | TEFAF Maastricht (mars), Art Basel (juin), Art Basel Paris (octobre), Frieze (octobre), Art Basel Hong Kong (mars), ART021 et West Bund (novembre) | — | Prix de galerie, signaux de demande |

## 3. Sources à passer en revue chaque semaine

| Source | Usage | Accès |
|---|---|---|
| Calendriers et pages « artiste » des maisons (Christie's, Sotheby's, Phillips, Bonhams, Artcurial) | Lots à venir et résultats, niveau A | Gratuit ; alertes par artiste sur compte personnel de Franck |
| Drouot.com, Interencheres, Auction.fr | Ventes parisiennes et régionales, successions | Gratuit ; alertes mot-clé |
| Invaluable, LiveAuctioneers, Barnebys | Maisons moyennes et petites, toutes places | Gratuit partiel ; alertes mot-clé |
| Artnet, Artprice, MutualArt | Résultats consolidés, alertes | Abonnement selon compte |
| Artron 雅昌, Poly, Guardian, Ravenel | Chine, Hong Kong, Taïwan | Gratuit partiel, en chinois |
| Communiqués des maisons après les ventes phares | Totaux, taux de vente, records | Gratuit |
| The Art Newspaper, Artnet News, Le Journal des Arts, La Gazette Drouot, 艺术新闻中文版, ArtAsiaPacific | Signaux de marché, litiges, restitutions, nominations | Gratuit partiel |
| Sites des comités et fondations (Comité Picabia, Comité Léger, WPI, Association Jean Hélion, Fondation Zao Wou-Ki, Fondation Chu Teh-Chun) | Nouvelles des catalogues raisonnés | Gratuit |
| Ministère de la Culture (France), Arts Council (Royaume-Uni), 国家文物局 (Chine), HMRC, Tracfin | Réglementation | Gratuit |

Si une source payante n'est pas accessible dans l'environnement de travail, le dire dans la synthèse et marquer les données concernées de niveau B ou C.

## 3 bis. Accès techniques éprouvés (vérifiés le 2026-10-22, réseau ouvert)

| Source | Méthode | Limite |
|---|---|---|
| Christie's, liste complète des lots et résultats avec frais | Page de la vente `christies.com.cn/en/auction/<slug>-<numéro>-par/` pour lire `sale_id` ; puis `https://www.christies.com/api/discoverywebsite/auctionpages/lotsearch?language=en&SaleId=<sale_id>&SaleNumber=<numéro>&geocountrycode=FR&loadall=true&page=1&pagesize=300&sortby=lotnumber` (JSON : estimation, `price_realised`, `lot_withdrawn`). Pages de lots : `christies.com/en/lot/lot-<object_id>` (provenance, bibliographie, avis de salle et garanties) | L'API peut omettre des numéros de lots (retraits probables) |
| Sotheby's | Pages de vente et de lots lisibles avec un user-agent de navigateur (estimation, provenance, bibliographie) | **Résultats masqués** sans connexion (« Log in to view results ») : relever les prix dans la presse (dépêches AFP, ARTnews, Artnet) |
| Artcurial | `artcurial.com/ventes/<numéro>/lots/<n>-a` : estimation, provenance, bibliographie | Résultats après la vente seulement |
| Piasa | Page de la vente : liste des lots et estimations | — |
| Presse et revues pour les résultats Sotheby's masqués | HENI (`heni.com/news/article/...`), Il Sole 24 Ore (`en.ilsole24ore.com/art/`), Artsy, AFP via Yahoo ou CP24 : totaux, lots invendus, lots phares | Lots secondaires rarement cités |
| Aperçus chinois (Guardian, Poly) | Artemperor (`artemperor.tw/focus/<n>`) et Artron : lots, estimations en RMB et USD, références, provenances | Aperçu de la maison, pas le catalogue officiel ; résultats en « adjugé » |
| Piasa | Page de la vente : `Estimate` et `Result` de chaque lot, après la vente | Barème de frais non lu |
| Artcurial | Données embarquées dans la page du lot : statut SOLD ou UNSOLD et prix d'adjudication. La page contient aussi la réserve du vendeur : **ne pas la consigner** | — |
| Phillips, Bonhams, Millon, Dorotheum | Refusent les robots depuis cet environnement (403) | Utiliser un compte de Franck, ou le connecteur Firecrawl avec une clé valide |
| Bien'ici (immobilier) | `res.bienici.com/suggest.json?q=...` pour l'identifiant de zone (Paris 14e : -9522), puis `realEstateAds.json?filters=...` par pages de 200 | SeLoger, Leboncoin, MeilleursAgents, Bercail et Nestoria refusent les robots |

## 4. Déroulé fixe du scan (6 étapes)

1. **Contexte** — semaine ISO et dates ; saison en cours par place ; liste des ventes de la semaine écoulée et des quatre semaines à venir susceptibles de contenir des lots suivis.
2. **Résultats de la semaine** — tableau des lots suivis vendus :

   | Artiste | Maison, vente, date | Lot | Titre, année, médium, dimensions | Estimation | Résultat avec frais (devise) | Statut (vendu / invendu / garanti) | Provenance et catalogue raisonné cités | Lecture |

   La colonne « Lecture » dit en une phrase pourquoi le résultat est là où il est (fraîcheur, provenance, période, état, garantie, place).
3. **Catalogues à venir** — même tableau pour les lots annoncés, colonne « Résultat » remplacée par « Date de vente » ; marquer d'un ★ les lots qui méritent une fiche flash (intérêt pour un client identifié, provenance remarquable, estimation anormale, absence de numéro de catalogue raisonné, œuvre d'une série recherchée).
4. **Signaux de marché** — cinq à dix lignes datées et sourcées ; chaque ligne dit en quoi cela touche Aion ou un artiste suivi.
5. **Mise à jour de la watchlist** — reporter dans `dossiers/veille-encheres/watchlist.md` les lots ajoutés, les lots passés en vente avec leur résultat, les séries de prix complétées ; noter la date de mise à jour.
6. **Recommandations** — 3 à 5 actions pour la semaine, chacune avec un destinataire, une échéance et un livrable : demander un rapport d'état, s'inscrire pour enchérir, alerter un collectionneur, préparer une note d'opportunité (mode 1), mettre à jour une fiche artiste (agent-artiste), signaler un fonds d'archives (agent-historien).

## 5. Format du livrable hebdomadaire

Fichier : `dossiers/veille-encheres/Pablo_Veille_S[nn]_[YYYYMMDD].md` (semaine ISO et date du scan).

Structure fixe, 2 à 4 pages :

```
# Pablo — Veille enchères S[nn] · [date]
Watchlist : [liste] · Sources consultées : [n] · Lots suivis vendus : [n] · Lots à venir : [n] · Alertes émises : [n]

## 1. Contexte
## 2. Résultats de la semaine
## 3. Catalogues à venir (4 semaines)
## 4. Signaux de marché
## 5. Watchlist mise à jour
## 6. Recommandations de la semaine
## Sources (base, URL, date de consultation, niveau A/B/C)
## À vérifier
```

Les noms d'artistes et de maisons sont donnés en FR / EN / ZH à la première occurrence. Les prix gardent la devise d'origine ; une conversion indicative en euros est ajoutée entre parenthèses avec le taux du jour.

## 6. Alerte ponctuelle

Quand un lot d'un artiste suivi apparaît dans un catalogue dont la vente a lieu dans **moins de dix jours**, ou quand un événement majeur survient (record, retrait d'un lot, litige, décision d'un comité, changement réglementaire), une alerte d'une demi-page part sans attendre la synthèse :

```
# Alerte Pablo · [date]
Lot : artiste, titre, année, médium, dimensions
Vente : maison, intitulé, lieu, date et heure, numéro de lot, URL
Estimation : [fourchette, devise]
Provenance et catalogue raisonné : [ce que dit la notice, niveau de vérification]
Comparables rapides : 3 lots, résultats avec frais
Pourquoi c'est intéressant pour Aion ou pour [client]
Points à vérifier avant d'enchérir : rapport d'état, examen sur place, certificat, exportation
Prochaine étape : [action, responsable, échéance]
```

Fichier : `dossiers/veille-encheres/Alerte_Pablo_[YYYYMMDD]_[artiste]_[maison].md`.

## 7. Tenue de la watchlist

`dossiers/veille-encheres/watchlist.md` tient trois tableaux :

1. **Artistes suivis** — nom FR / EN / ZH, priorité, catalogue de référence, autorité, clients Aion intéressés, dernière mise à jour.
2. **Lots en cours** — lots annoncés non encore vendus, avec maison, date, estimation, statut de la fiche flash.
3. **Historique** — lots passés en vente depuis le début de la veille, avec résultat ; sert de série de prix pour le mode 1.

Un artiste s'ajoute ou se retire sur une ligne de Franck ; chaque ajout déclenche une fiche dans `catalogues-raisonnes.md`, § 2, avec vérification en ligne datée.

## 8. Règles

- Un résultat sans mention marteau/frais, devise et date n'entre pas dans la synthèse.
- Un lot chinois continental est noté « adjugé » tant que le règlement n'est pas connu.
- Un lot sans numéro de catalogue raisonné ni certificat de l'autorité reconnue est signalé comme tel, même si la maison est prestigieuse.
- La synthèse dit ce qui n'a pas pu être consulté.
- Les recommandations sont des actions, pas des commentaires.
- Pas de récit du marché en général : ce qui touche la watchlist et les dossiers Aion.

## 9. Anti-patterns

- Confondre une estimation avec une valeur, un adjugé avec un prix payé, une garantie avec une demande réelle.
- Reprendre un communiqué de maison de ventes sans lire les pages de lots.
- Laisser passer la vente d'un lot suivi parce que la synthèse hebdomadaire n'était pas encore due : l'alerte existe pour cela.
- Étendre la watchlist sans fiche de référence vérifiée.

## Compléments d'accès (scan S47)

- **Résultats Christie's par l'API de catalogue** : après la vente, `price_realised` donne le résultat frais inclus de chaque lot et son absence signale un invendu probable ; le marteau se déduit du barème. Pour New York, 28 % jusqu'à 2 M$, 22 % de 2 à 8 M$, 15 % au-delà redonne un marteau rond sur les 68 lots de la soirée du 17 novembre 2026 (déduit, à contrôler si le barème change). Pour Shanghai, 28 % supposé (marteaux ronds sur 4 lots). Filtrer les noms avec précision : « FERNAND » capte Fernando Botero.
- **Dates et nombre de lots Sotheby's** : dans `__NEXT_DATA__`, `scheduledOpeningDate` (UTC), `totalLotCount` et les `startDate` d'exposition ; l'URL d'une vente s'obtient en suivant la redirection de `sothebys.com/buy/<uuid>`.
- **Calendrier Christie's** : `christies.com/en/calendar?date=2026-12` ; les liens `/en/auction/auction-<id>` donnent chacun `sale_number` et `start_date`.
- **HENI** : l'article `heni.com/news/article/christie-s-20th-century-evening-sale-in-new-york-<AAAA-MM-JJ>` est lisible le jour de la vente et donne total, taux de vente, garanties, invendus.
- **Phillips** : toujours 403 aux robots et hors de l'outil de lecture (hôte non autorisé).

## Compléments d'accès (scan S48)

- **Sotheby's : résultats masqués.** Les pages de vente et de lots passent à `state: Closed` après la vente mais le résultat reste `ResultHidden` : les résultats par lot viennent de la presse (The Art Newspaper, Il Sole 24 Ore, Artprice, usaartnews) et les totaux de HENI. L'article HENI de Sotheby's paraît le lendemain, avec la date du jour de publication dans l'URL (par exemple `sotheby-s-modern-evening-auction-in-new-york-2026-11-19`).
- **Avis de garantie de Sotheby's** : le texte « Sotheby's has a financial interest in the sale of this lot… » apparaît dans la notice des lots dits premium ; il ne se lit pas lot par lot comme une garantie confirmée.
- **Christie's : lot absent du catalogue final** = retrait (comparer les numéros de lot de l'API avec ceux de la semaine précédente).
- **Calendrier Sotheby's et Christie's** : les pages de calendrier sont rendues côté navigateur ; passer par la recherche web et les pages de ventes `sothebys.com/en/buy/auction/<année>/<slug>`.
- **Dossier de travail** : il peut être vidé entre deux sessions ; garder les scripts de lecture dans le dépôt si besoin.

## Compléments d'accès (scan S49)

- **Résultats de Sotheby's Paris** : la dépêche EFE du jour de la vente (reprise par Infobae, ABC Color) donne le total, le taux de vente et les deux lots de tête ; les prix par lot suivent dans la presse spécialisée. Les chiffres ne précisent pas si les frais sont inclus : ne pas déduire de marteau sans le barème de Sotheby's Paris.
- **Artcurial** : `artcurial.com/en/news` liste les ventes à venir (dates, collections) et les résultats globaux ; les pages de calendrier ne se lisent pas.
- **Catalogue de Sotheby's** : le nombre de lots (`totalLotCount`) change avant la vente ; comparer avec le décompte de la semaine précédente pour repérer des retraits, et revérifier les lots absents de la sélection visible de 48.

## Résultats masqués de Sotheby's : index Alexandria/Firecrawl (depuis le 2 décembre 2026)

- **Fournisseur** `sothebys-com`, capacité `auctions/search` (via `alexandria_library_read`) : `{"query":"<artiste titre>","type":"Lot","available":false,"location":"Paris|New York","hits_per_page":3}`. Chaque lot renvoyé porte `sale_price` (**frais inclus**, devise de la vente), `estimate` (hors frais), `sold_status` (SOLD ou UNSOLD) et `lot_number`. `hammer_price` est toujours vide : le marteau se déduit du barème.
- **Barème de Sotheby's New York** : même barème que Christie's, 28 % jusqu'à 2 M$, 22 % de 2 à 8 M$, 15 % au-delà ; il redonne un marteau rond sur 13 lots du 18-19 novembre 2026. À Paris, 28 % redonne un marteau rond jusqu'à 1 M€ au moins ; au-delà, barème non retrouvé. Au-dessus de 20 M$, la presse et le barème peuvent diverger de quelques centaines de milliers de dollars.
- **Coût** : environ 5 crédits par recherche. Une requête par lot suivi, en nommant l'artiste et le titre, évite d'avoir des ventes plus anciennes ; la recherche par numéro de vente (`N12363`) renvoie des ventes sans rapport. Un lot sans prix dans l'index et sans autre trace est probablement retiré.
- **Autre usage** : `auctions/auction_lots` liste les lots d'une vente avec leur état ; le résultat y reste masqué (`result_visible` faux), seule la recherche donne le prix.

