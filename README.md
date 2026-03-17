# Classification de données textuelles et visuelles – Apprentissage supervisé et non supervisé

## 📌 Description du projet

Ce projet a été réalisé dans le cadre de la L2 MIASHS (Université Paul Valéry) sous la direction de Mme Nafissa KHIARI.  
L’objectif est d’explorer des techniques d’**apprentissage non supervisé** et **supervisé** pour classer des images et leurs légendes en différentes catégories : **drôle**, **nature**, **moment de vie**, et **citation**.

Le projet démontre la capacité des algorithmes à extraire des connaissances utiles à partir de données visuelles et textuelles, tout en mettant en évidence leurs limites.

---

## 🧠 1. Apprentissage non supervisé (images)

### 🖼️ Jeu de données
- 100 images réparties en 4 catégories : drôle, nature, moment de vie, citation
- Source : [Kaggle – Instagram Images with Captions](https://www.kaggle.com/datasets/prithvijanjale/instagram-images-with-captions)

### ⚙️ Chaîne de traitement
1. **Importation des images** (widget `Import Images`)
2. **Extraction des caractéristiques visuelles** avec `Image Embedding` (modèle InceptionV3)
3. **Clustering K-means** (4 clusters)
4. **Réduction de dimension** avec MDS pour visualisation
5. **Calcul des distances** (cosinus)
6. **Clustering hiérarchique**

### 📊 Résultats
- Les images ont été correctement regroupées par catégories
- Des sous-catégories ont émergé (ex : paysages avec mer vs verdure)
- Quelques erreurs de classification dues à des similarités visuelles

---

## 📝 2. Apprentissage supervisé (légendes)

### 📄 Jeu de données
- Fichier CSV contenant des légendes associées aux 4 catégories
- Nettoyage des textes : suppression des mots vides, verbes d’état, etc.

### ⚙️ Chaîne de traitement
1. **Importation des données** (`Corpus`)
2. **Nettoyage** (`Process Text`)
3. **Transformation en sac de mots** (`Bag of Words`)
4. **Modèles de classification** :
   - Naive Bayes
   - Régression Logistique
5. **Évaluation** : `Test & Score`, matrice de confusion
6. **Prédiction** sur un corpus non étiqueté

### 📊 Résultats
| Modèle | Citation | Drôle | Moment de vie | Nature |
|--------|----------|-------|----------------|--------|
| Naive Bayes | 17/20 | 20/20 | 17/20 | 16/20 |
| Régression Logistique | 16/20 | 20/20 | 18/20 | 17/20 |

- Excellente performance pour la catégorie **drôle**
- Confusions fréquentes entre **drôle** et d’autres catégories (similitudes textuelles)

---

## 🛠️ Technologies utilisées

- **Orange Data Mining** (widgets : Import Images, Image Embedding, K-means, MDS, Corpus, Process Text, Bag of Words, Test & Score, etc.)
- **Modèles pré-entraînés** : InceptionV3 (extraction de caractéristiques)
- **Algorithmes** : K-means, clustering hiérarchique, Naive Bayes, régression logistique

---


---

## 🚀 Objectifs pédagogiques

- Comprendre la différence entre apprentissage supervisé et non supervisé
- Manipuler des données visuelles et textuelles
- Évaluer et comparer des modèles de classification
- Identifier les limites des algorithmes face à des données ambiguës

---

## 👩‍💻 Auteure

**Lydia Moutchachou**  
Étudiante en L2 MIASHS – Université Paul Valéry Montpellier 3  
📧 moutchachoulydia@gmail.com  
🔗 [GitHub](https://github.com/lydiamtch)

---

## 📎 Liens utiles

- [Lien vers le dataset Kaggle](https://www.kaggle.com/datasets/prithvijanjale/instagram-images-with-captions)
- [Documentation Orange Data Mining](https://orangedatamining.com/)

