# TP4 : la catastrophe de Marcinelle (1956) dans la presse belge

Travail final du cours *Traitement automatique de corpus* (STIC-B545, ULB).

## Sujet et corpus

- **Requête sur CAMille :** `"catastrophe de Marcinelle" OR "Bois du Cazier"`, de 1927 à 2004, en français.
- **991 documents** : 772 pages de 1956 à 1970 (corpus principal, presque entièrement *Le Soir* et *Le Drapeau rouge*), 90 pages de 1930 (coup de grisou dans la même mine, utilisé comme comparaison) et 129 autres.
- Les données ne sont pas dans le dépôt (le dossier `data` est ignoré par git). Pour relancer les notebooks, exporter la requête depuis CAMille (ZIP et XLSX) et placer les textes dans `data/tp4_marcinelle/txt` et le fichier XLSX dans `data/tp4_marcinelle`.

## Contenu du dossier

| Fichier | Contenu | Hypothèses |
|---|---|---|
| `tp4.ipynb` | **les huit notebooks rassemblés**, avec une introduction et un bilan par partie | toutes |
| `01_exploration_corpus.ipynb` | chargement, recollage des mots coupés par l'OCR, groupes, journaux, pages par mois, concordances ; enregistre `corpus_prepare.pkl` | H1 |
| `02_frequences_nuages.ipynb` | pages entières contre fenêtres de contexte, nationalités, familles de mots, nuages par phase | H2, H4 |
| `03_entites_nommees.ipynb` | entités nommées (spaCy) en 1930 et en 1956, dimension internationale | H2, H6 |
| `04_sentiment.ipynb` | TextBlob-FR et modèle BERT, vérification à la main | H3, H5 |
| `05_mots_cles_journaux.ipynb` | Yake, mots distinctifs et familles de mots par journal | H5 |
| `06_clustering.ipynb` | TF-IDF, K-Means, ACP et nuages par groupe | H4, H6 |
| `07_word2vec.ipynb` | modèle global et un modèle par journal | H5 |
| `08_wikidata_personnes.ipynb` | technique supplémentaire : personnes citées par journal, enrichies avec l'API de Wikidata | H5, H6 |
| `*.png` | graphiques et nuages utilisés dans le rapport | |

Les notebooks 02 à 08 lisent le fichier `data/tp4_marcinelle/corpus_prepare.pkl` créé par le notebook 01 : il faut donc exécuter le notebook 01 en premier. Chaque notebook indique dans son introduction le notebook des TP précédents (`tps/tp1`, `tps/tp2`, `tps/tp3`) dont il reprend la méthode.

## Bibliothèques

pandas, matplotlib, nltk, wordcloud, spaCy (`fr_core_news_md`), textblob-fr, transformers (`philschmid/pt-tblard-tf-allocine`), yake, scikit-learn, gensim, unidecode, requests.
