# IA avancée — TP de machine learning et deep learning

TP réalisés en **ING5 Data & IA (S1) à ESIEE-IT**.

| TP | Sujet | Notebook |
|---|---|---|
| TP1 | Matrice de confusion, courbes d'apprentissage, validation croisée 5-fold, biais/variance, MLP entraîné par *bootstrap* | `TP1/Sujet_TP1.ipynb` |
| TP2 | Apprentissage non supervisé (PCA, UMAP, k-means, silhouette sur MNIST) puis *ensembling* / XGBoost sur Titanic | `TP2/TP2_Smain_Belghazi.ipynb` |
| TP3 | Réseaux de neurones convolutifs (CNN) et transfer learning (EfficientNet) | `TP3/Sujet TP3_P1.ipynb` |
| TP4 | Réseaux récurrents : séries temporelles (sinus, Mackey-Glass) puis analyse de sentiment IMDB avec LSTM / LSTM bidirectionnel | `TP4/` |
| TP5 P1 | Transfer learning EfficientNetB0, fine-tuning et segmentation (Weizmann Horses) | `TP5-Sujet p1/` |
| TP5 P2 | Détection de points clés, descripteurs, *feature matching* et tracking | `TP5-Part2/` |

## Données non versionnées

Les tableaux `X.npy` / `y.npy` (jusqu'à 375 Mo), le jeu IMDB, le jeu Weizmann Horses et la séquence vidéo *Car4* sont trop lourds pour GitHub. Les notebooks indiquent comment les charger.

**Technos :** Python, scikit-learn, TensorFlow/Keras, XGBoost, UMAP, OpenCV, pandas
