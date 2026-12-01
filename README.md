# Surveillance de la pollution et des déchets plastiques

Projet Computer Vision — **LAZIZ HAJAR et JIHANE HAMOUCHI**, Faculté des Sciences Semlalia, Université Cadi Ayyad, Marrakech.

État d’avancement : détection avec YOLO11n et Faster R-CNN ; entraînement Mask R-CNN en cours pour la segmentation d'instances.

## Rapport

- [Rapport d'avancement PDF](reports/rapport_avancement.pdf)
- [Source LaTeX](reports/rapport_avancement.tex), figures dans `reports/assets/`

## Notebooks

| Fichier | Contenu | Sorties enregistrées |
|---|---|---|
| [taco_faster_rcnn_kaggle_t4x2.ipynb](notebooks/taco_faster_rcnn_kaggle_t4x2.ipynb) | Pipeline Faster R-CNN pour Kaggle T4 ×2 | Non |
| [rcnn-plastique.ipynb](notebooks/rcnn-plastique.ipynb) | Faster R-CNN ResNet50-FPN V2, 25 époques | Oui : logs, test, exemples |
| [YOLOv8n_TACO_test.ipynb](notebooks/YOLOv8n_TACO_test.ipynb) | Pipeline YOLOv8n, travail antérieur | Résultats non présentés |
| [YOLO11n_TACO_test.ipynb](notebooks/YOLO11n_TACO_test.ipynb) | Pipeline YOLO11n | Non |
| [yolo11.ipynb](notebooks/yolo11.ipynb) | YOLO11n, 50 époques et évaluation | Oui |
| [Mask_RCNN_TACO_Finetuning_FINAL_v4.ipynb](notebooks/Mask_RCNN_TACO_Finetuning_FINAL_v4.ipynb) | Mask R-CNN V4, gestion mémoire GPU | Non, résultats à venir |

Les notebooks fournis sont archivés sans modification, sorties comprises. Aucun réentraînement n'a été effectué pour leur publication. Les checkpoints et les datasets ne sont pas inclus.

## Résultats enregistrés

| Expérience | Ensemble | Classes | mAP50 | mAP50–95 |
|---|---|---:|---:|---:|
| Ancien YOLO11n, 10 époques | Validation, ancien rapport `comparaison.pdf` | 18 | 24,55 % | 16,60 % |
| YOLO11n, 50 époques | Validation, 1 704 images | 18 | 37,7 % | 28,5 % |
| YOLO11n, 50 époques | Test, 100 images | 18 | 69,5 % | 53,8 % |
| Faster R-CNN, 25 époques | Test, 160 images | 6 | 33,64 % | 21,54 % |
| Mask R-CNN | Entraînement en cours | 6 | À mesurer | À mesurer |

**Ces scores ne constituent pas un classement direct** : les classes et partitions diffèrent. Le test YOLO est petit et nettement meilleur que sa validation ; vérifier les scènes et doublons. Le mapping Faster R-CNN inclut actuellement `Paper straw` et exclut les images sans cibles. Le mapping Mask R-CNN est différent.

YOLOv8n est mentionné comme travail antérieur, sans résultats ni comparaison avec les autres modèles.

## Exécution

1. Importer le notebook choisi dans Kaggle et activer Internet et le GPU. Faster R-CNN utilise deux T4 avec DDP ; Mask R-CNN V4 utilise un batch de 1.
2. Pour Faster/Mask R-CNN, ajouter TACO au format COCO avec `annotations.json` et les dossiers `batch_*` (le run fourni utilise `kneroma/tacotrashdataset`). Vérifier les chemins et les classes avant exécution.
3. Pour YOLO, utiliser l'export `vencerlanz09/taco-dataset-yolo-format` ou configurer une source locale. Les fichiers YOLO contiennent des chemins Colab comme `/content/taco.yaml` : adapter ce chemin à `/kaggle/working/taco.yaml` dans une nouvelle session Kaggle, ou créer son dossier parent. Les archives originales sont conservées.
4. Exécuter les cellules dans l'ordre. Les cellules d'installation indiquent les dépendances : PyTorch/Torchvision, pycocotools, Ultralytics, kagglehub, PyYAML, NumPy, pandas, matplotlib, Pillow ; Mask R-CNN ajoute torchmetrics.
5. Télécharger les checkpoints, métriques, mappings et splits produits dans le répertoire de travail. Ne pas choisir les hyperparamètres à partir du test.

Versions consignées dans le run Faster : torch `2.11.0+cu130`, torchvision `0.26.0+cu130`. Le run YOLO indique Ultralytics `8.4.224`. Ce sont des informations de provenance, pas un environnement verrouillé testé sur toutes les plateformes.

### Recompiler le rapport

Depuis `reports/`, avec Tectonic installé :

```sh
tectonic rapport_avancement.tex
```

Les figures nécessaires sont incluses. Logo UCA-FSSM fourni par les autrices.

## Prochaines étapes

- Terminer et évaluer Mask R-CNN sur les boîtes et masques.
- Harmoniser taxonomies et splits ; vérifier les doublons et scènes proches.
- Corriger la sélection des catégories et analyser les classes rares.
- Vérifier l'avertissement de scheduler dans l'entraînement Faster R-CNN.
- Évaluer sur des scènes locales indépendantes et intégrer les checkpoints dans une démonstration.

## Sources

[TACO](https://github.com/pedropro/TACO) · [Torchvision](https://docs.pytorch.org/vision/stable/models.html) · [YOLO11](https://docs.ultralytics.com/models/yolo11/)

## Modèle retenu pour la suite

**YOLO11n est le modèle principal retenu provisoirement pour poursuivre le développement et la démonstration.** Son checkpoint évalué et sa taille compacte motivent ce choix. Les tests actuels ne démontrent pas une supériorité générale sur Faster R-CNN, car les taxonomies et partitions diffèrent. YOLOv8n est exclu de la comparaison. Mask R-CNN reste en cours d’entraînement pour la segmentation.
