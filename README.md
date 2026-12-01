# Data Mining : notes de cours (INSA CVL)

Squelette LaTeX d'un cours de data mining, basé sur le template INSA CVL (charte rouge/gris, en-tête
avec logo, page de titre, sommaire, glossaire, bibliographie biblatex/APA, encadrés, QCM).
**Un chapitre = un fichier `chap_<nom>.tex`.**
**Avancement :** les parties I à III (chapitres 1 à 10) sont rédigées, avec leurs entrées de glossaire et leurs références.
Les parties IV à VII restent des squelettes : chaque section est remplie de repères gris « À rédiger : … » qui donnent les
sources (diapos, livres, TD) et le contenu attendu ; les QCM sont encore des gabarits.

## Compilation

```bash
pdflatex main.tex
biber main            # bibliographie (biblatex + biber, style APA)
pdflatex main.tex
pdflatex main.tex     # 2 passes : sommaire, renvois, glossaire, figures TikZ
```

Il faut une distribution TeX Live/MiKTeX complète (avec `biblatex-apa`, `algorithms`, `algorithmicx`, babel-french) et `biber`.
`images/logo_insa.png` est fourni (copié du template).
**À renseigner :** `\docprof` dans le bloc « Informations du document » de `main.tex` (repris du template :
`STI 5A - ASL-IA`, à vérifier).

## Repères de rédaction

| Macro | Usage |
|---|---|
| `\aredi{…}` | paragraphe de repère « À rédiger » (contenu attendu, sources, figure ou tableau à prévoir) |
| `\aredil{…}` | même repère, en ligne (dans une liste, une case de tableau, un énoncé) |
| `\sourcesredac{…}` | sources du chapitre, en tête de chapitre |
| `\notesredacfalse` | à mettre dans `main.tex` (juste sous `\notesredactrue`) pour masquer tous les repères |

Abréviations des sources dans les repères :

| Abréviation | Source |
|---|---|
| Diapos *n*--*m* | pages des slides du cours (R. Ciucanu, d'après Tan, Steinbach, Kumar) |
| TSK1 | Tan, Steinbach, Kumar, *Introduction to Data Mining*, 1re éd., 2006 (numérotation des diapos : ch. 1, 4, 6, 8) |
| TSK2 | Tan, Steinbach, Karpatne, Kumar, 2e éd., 2019 (chapitres renumérotés : 3 classification, 5 associations, 7 clustering) |
| HKP | Han, Kamber, Pei, *Data Mining: Concepts and Techniques*, 3e éd., 2012 |
| ZM | Zaki, Meira, *Data Mining and Machine Learning*, 2e éd., 2020 |
| SOL | manuel de solutions de TSK1 (« SOL ch. 8 ex. 16 » = exercice 16 du chapitre 8) |
| TD | sujets « TD Clustering » (parties I et II) et « TD Règles d'association » (partie III) |

## Arborescence

```
main.tex              Préambule, informations du document, ordre des chapitres et des parties
pagetitre.tex         Page de titre (motif : tâches / prétraitement / données)
introduction.tex      Introduction (non numérotée) : objectifs, public, plan en 6 parties + conclusion + QCM, parcours de lecture

  Partie I : Fondations
chap_presentation.tex     1.  Présentation générale de la fouille de données
chap_donnees.tex          2.  Les données : types, qualité, prétraitement et proximité
  Partie II : Analyse de clusters
chap_clusters.tex         3.  Analyse de clusters : notions de base
chap_kmeans.tex           4.  K-means
chap_hierarchique.tex     5.  Clustering hiérarchique
chap_dbscan.tex           6.  DBSCAN et évaluation d'un clustering
  Partie III : Analyse d'associations
chap_associations.tex     7.  Règles d'association : problème et définitions
chap_apriori.tex          8.  Itemsets fréquents et algorithme Apriori
chap_regles.tex           9.  Représentations compactes et génération des règles
chap_evalmotifs.tex      10.  Évaluation des motifs et extensions
  Partie IV : Classification
chap_classification.tex  11.  Classification : définition et démarche générale
chap_arbres.tex          12.  Arbres de décision
chap_surapprentissage.tex 13.  Surapprentissage et évaluation des classifieurs
chap_autresclassifieurs.tex 14.  Autres techniques de classification
  Partie V : Compléments
chap_anomalies.tex       15.  Détection d'anomalies
  Partie VI : Mettre en œuvre
chap_outils.tex          16.  Outils et chaîne de traitement
chap_etudecas.tex        17.  Étude de cas : regrouper des pays

conclusion.tex        Conclusion (non numérotée)

  Partie VII : Auto-évaluation
QCM.tex               136 QCM (8 par chapitre, chapitres 1 à 17) à rédiger, imprimables + corrigés

glossaire.tex         96 termes listés par chapitre (définitions des chapitres 1 à 10 rédigées, les autres « À définir »)
sources.bib           Bibliographie : livres de référence, supports du cours et articles fondateurs (à vérifier)
images/               logo_insa.png
```

**Fil conducteur.** Les parties I à IV suivent le plan des supports (introduction, clustering, règles d'association,
classification). La partie I est complétée par le chapitre « Les données », qui n'est pas dans les diapos mais dont le TD
dépend (centrage-réduction, ACP, distances). Les chapitres 6, 10 et 14 prolongent les diapos avec les sujets du livre
(DBSCAN et évaluation du clustering, évaluation des motifs, autres classifieurs) ; le chapitre 15 couvre la détection
d'anomalies, annoncée à la diapo 14. La partie VI met en œuvre les méthodes en Python (outils, étude de cas du TD).

## Correspondance avec les supports

| Chapitre | À reprendre depuis |
|---|---|
| 1 Présentation générale | Diapos 3--24 ; TSK1 ch. 1 ; HKP ch. 1 |
| 2 Les données *(complément)* | TSK1 ch. 2--3 et annexe B ; HKP ch. 2--3 ; TD §3 |
| 3 Notions de clustering | Diapos 25--40 ; TSK1 §8.1 |
| 4 K-means | Diapos 41--67 ; TSK1 §8.2 ; TD §1 |
| 5 Clustering hiérarchique | Diapos 68--95 ; TSK1 §8.3 ; TD §2 |
| 6 DBSCAN et évaluation *(complément)* | TSK1 §8.4--8.5, ch. 9 ; HKP §10.4, 10.6 |
| 7 Règles d'association : problème | Diapos 22--23, 96--102 ; TSK1 §6.1 ; SOL ch. 6 ex. 1, 2, 5, 6 ; TD2 |
| 8 Itemsets fréquents et Apriori | Diapos 102--111 ; TSK1 §6.2, 6.5--6.6 ; SOL ch. 6 ex. 6, 7, 10 ; TD2 §1--3 (MLxtend, Spark) |
| 9 Représentations compactes et règles | Diapos 112--121 ; TSK1 §6.3--6.4 ; SOL ch. 6 ex. 3 |
| 10 Évaluation des motifs et extensions *(complément)* | TSK1 §6.7--6.8, ch. 7 ; HKP §6.3, ch. 7 ; SOL ch. 6 ex. 12, 17--20 |
| 11 Classification : démarche | Diapos 9--13, 15--17, 122--126 ; TSK1 §4.1--4.2 |
| 12 Arbres de décision | Diapos 127--167 ; TSK1 §4.3 |
| 13 Surapprentissage et évaluation | Diapos 168--176 ; TSK1 §4.4--4.6 (la fin du chapitre dépasse les diapos) |
| 14 Autres classifieurs *(complément)* | Diapo 126 ; TSK1 ch. 5 ; HKP ch. 8--9 |
| 15 Détection d'anomalies *(complément)* | Diapo 14 ; TSK1 ch. 10 ; HKP ch. 12 |
| 16 Outils et chaîne de traitement | TD (objectifs, modalités de rendu) |
| 17 Étude de cas | TD §3 (Country-data) |

Les diapos s'arrêtent à la diapo 176 (post-élagage des arbres de décision) : tout ce qui suit dans le plan
(évaluation des classifieurs, autres techniques, anomalies) est une extension fondée sur le livre et le web, à confirmer
avec le programme réel du cours. Les TD de clustering et de règles d'association sont connus : le second s'appuie sur les
chapitres 7 et 8 (encadrés « Pour le TD » de la section 8.9). Le chapitre 12 (arbres de décision) ne renvoie à un TD qu'à titre
d'hypothèse.

## Outils du template (inchangés)

- Encadrés : `definition`, `resultat`, `remarque`, `pointcle`, `aretenir`, `savoirfaire`, `exercice`, `correction`.
- Styles TikZ : `svc`, `svcgris`, `bus`, `flux`, `pcli`, `pfoc`, `psvc`, `pdat`, `pgris`, `etiqf`, `fluxo`, `fluxr`, `fluxd`,
  `num`, `callout`, `acteur`, `vie`, `msg`, `rep` (voir `main.tex`) ; macros `\seqmsg` et `\seqrep` pour les diagrammes de séquence.
- Code : style `listings` (`terminal`, `darkterminal`, `verbatimlike`) ; les squelettes utilisent `[language=Python]`.
- Renvois : `\label`/`\ref` préfixés (`chap:`, `sec:`, `fig:`, `tab:`, `ex:`, `alg:`). Un chapitre a pour label `chap:<nom>`
  (ex. `\ref{chap:kmeans}`) ; ses sous-sections `sec:<préfixe>-<sujet>` et ses exercices `ex:<préfixe>-<sujet>`.
- Glossaire : `\gls{kmeans}` ; bibliographie : `\parencite{tsk-2006}`.
- Parties : chaque `\part{…}\label{part:…}` et son `\partdesc{…}` sont en tête du premier chapitre de la partie.

## Ajouts par rapport au template

- **Algorithmes** : paquets `algorithm` et `algpseudocode` (pseudo-code en français), numérotés par chapitre
  (« Algorithme 4.1 ») ; liste des algorithmes en option, commentée dans `main.tex`.
  Modèle : `\begin{algorithm}[!ht]\caption{Titre}\label{alg:nom}\begin{algorithmic}[1]\State …\end{algorithmic}\end{algorithm}`.
- **Repères de rédaction** (`\aredi`, `\aredil`, `\sourcesredac`), décrits plus haut.
- **Encadré « Pour le TD »** (`pourtd`) : méthode, pièges et valeurs de contrôle pour les TD, sans les réponses ;
  code Python dans le style `listings` `pycode`.
- **Page de titre** : motif adapté (tâches, prétraitement, données).
- `\nocite{*}` avant la bibliographie : toutes les entrées de `sources.bib` sont imprimées tant que le texte ne les cite pas.

## QCM (`QCM.tex`)

Même mécanisme que dans le template (macros `\qcmchap` et `\qcmq`, 8 questions par chapitre : 3 faciles, 2 intermédiaires,
2 avancées, 1 de maîtrise, soit 17 points par chapitre et 289 points au total). Les questions sont des gabarits :
réponse `?`, propositions `…`. Pour rédiger une question, remplacer les arguments de `\qcmq` (voir l'en-tête de `QCM.tex`) ;
les renvois du corrigé (`\qr`, `\qrc`, `\qrf`, `\qrt`) doivent viser des labels existants. Ajouter ou retirer un chapitre :
ajouter ou retirer son bloc `\qcmchap` + 8 `\qcmq`, puis mettre à jour les nombres de questions et de points (`QCM.tex`,
introduction).
# data_mining_tex
