# TP1 : Web scraping et APIs sur le corpus CAMille

## 1. Présentation

Ce TP poursuit deux objectifs :

1. récupérer automatiquement les 51 fichiers PDF du corpus CAMille par web scraping, puis explorer ces documents ;
2. enrichir le corpus en interrogeant une API publique.

Les deux notebooks se trouvent dans ce dossier. Ils sont adaptés des notebooks du cours (`module1/s3_scrape.ipynb` et `module1/s2_api.ipynb`), qui restent intacts.

## 2. Scraping des 51 PDF (`s3_scrape.ipynb`)

**Méthode.** Le notebook télécharge la page https://max.de.wilde.web.ulb.be/camille/ avec Requests, repère les liens vers des PDF avec BeautifulSoup, puis télécharge chaque fichier dans `data/pdf`. Pour respecter le serveur, il s'identifie (en-tête `User-Agent`) et attend une seconde entre deux téléchargements. Il ne télécharge pas un fichier déjà présent, et il vérifie que chaque fichier reçu est un vrai PDF.

**Résultats.**
- La page contient bien **51 liens** vers des PDF, et les 51 fichiers sont présents et valides.
- Les fichiers étaient déjà présents, donc le notebook démontre le téléchargement autrement : il télécharge trois PDF dans un dossier temporaire et vérifie qu'ils sont identiques aux originaux (même empreinte SHA-256).

## 3. Exploration du corpus

L'exploration porte sur les 51 fichiers, avec PyMuPDF :

- chaque document est **une seule page** de journal, très dense : **6 989 mots** en médiane, de 2 100 à 10 536 mots ;
- le corpus couvre **1836 à 1950** et **17 journaux**, avec 3 pages par journal ;
- les 51 pages semblent **en français**. La méthode compte des mots très courants en français et en néerlandais : elle reste approximative ;
- **l'OCR est de qualité variable** : en moyenne, seuls **64 %** des mots sont formés uniquement de lettres (42 % pour certaines pages). Les extraits montrent de nombreuses erreurs, par exemple « diplCmo d'institairke » pour « diplôme d'institutrice ».

## 4. Enrichissement avec l'API Wikidata (`s2_api.ipynb`)

**Choix de l'API.** Le cours utilise Nominatim et REST Countries. Nous avons choisi une autre API de la liste [public-apis](https://github.com/public-apis/public-apis) (catégorie *Open Data*) : [Wikidata](https://www.wikidata.org/w/api.php?action=help), la base de connaissances libre de Wikimedia. Elle est gratuite, ne demande pas de clé pour la lecture, et relie chaque lieu, personne ou organisation à un identifiant unique (par exemple `Q12887` pour Schaerbeek). C'est utile pour un corpus historique, car cela permet de relier un mot du journal à une entité précise.

**Méthode.**
1. extraction du texte des 51 PDF avec PyMuPDF ;
2. détection automatique des lieux avec le modèle français de spaCy, puis retrait des faux lieux (« Etat », « Nord », « Belge »...) ;
3. recherche des 20 lieux les plus cités dans Wikidata, avec une règle de choix en cas de noms ambigus ;
4. vérification humaine des correspondances ;
5. enregistrement dans `camille_lieux_wikidata.csv` et carte des lieux européens (`carte_lieux_camille.png`).

**Résultats.** Les 20 lieux sont reliés à une entité Wikidata, avec leur description, leur pays, leurs coordonnées et leur population actuelle. Les lieux les plus cités sont belges (Bruxelles : 175 mentions dans 37 documents ; puis Liège, Anvers, Namur, Charleroi). Les grandes puissances voisines sont aussi très présentes (Paris, Allemagne, Londres). Le Congo apparaît dans 14 documents, de 1895 à 1949.

**Limites.**
- **Les noms ambigus.** Un premier essai reliait « Charleroi » à une localité de Pennsylvanie et « Mons » à une commune du Var. Il a fallu une règle adaptée à la presse belge, puis une correction manuelle pour « Congo » (relié d'abord à la république de Brazzaville). Le lien « Amérique » → États-Unis reste incertain.
- **Wikidata décrit le monde actuel.** Les populations datent de 2018 à 2026, et les dates de création des pays correspondent aux États actuels (Allemagne : 1949, Italie : 1946).
- **La détection des lieux dépend de l'OCR**, qui déforme une partie des noms.
- **Le service limite les requêtes** : il refuse les appels trop rapprochés (code 429), donc le programme attend et réessaie.

## 5. Fichiers

| Fichier | Contenu |
|---|---|
| `s3_scrape.ipynb` | scraping des 51 PDF, vérification et exploration du corpus |
| `s2_api.ipynb` | détection des lieux et enrichissement avec l'API Wikidata |
| `camille_lieux_wikidata.csv` | les 20 lieux enrichis (identifiant Wikidata, pays, coordonnées, population...) |
| `carte_lieux_camille.png` | carte des lieux européens les plus cités |

L'ancien fichier `camille_lieux_geographiques.csv`, produit avec Nominatim, a été retiré : il reposait sur l'API du cours.
