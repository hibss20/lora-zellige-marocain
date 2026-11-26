# Génération de zellige marocain avec LoRA

Projet d’IA générative visuelle · Hiba Lahyani & Youssef essahli· 5ᵉ année IASD · EMSI Rabat

Stable Diffusion 1.5 est adapté à la génération de motifs de zellige. Le projet compare le modèle de base et quatre variantes LoRA sur 8 prompts et 3 graines, soit 120 images.

## Exécution dans Colab

1. Ouvrir le notebook de l’étape souhaitée et activer le GPU pour les notebooks 02 à 05.
2. Exécuter la cellule d’installation du notebook et redémarrer la session si Colab le demande.
3. Pour refaire l’expérience, suivre les notebooks numérotés. Le notebook 01 prend l’archive des photos et produit le ZIP préparé pour le notebook 03. Le notebook 03 produit les poids nécessaires au notebook 04.
4. Pour tester uniquement l’interface, ouvrir [05_demo.ipynb](notebooks/05_demo.ipynb), puis importer `lora_zellige_4_variantes.zip` depuis les fichiers de remise lorsque Colab le demande. Choisir un motif et cliquer sur **Générer**.

## Résultats

| Configuration | Respect du prompt | Cohérence visuelle |
|---|---:|---:|
| Modèle de base | 73,6 % | 1,33/2 |
| Rang 4 · 400 étapes | 73,6 % | 1,79/2 |
| Rang 4 · 800 étapes | 66,7 % | 1,67/2 |
| Rang 8 · 400 étapes | 66,7 % | 1,50/2 |
| Rang 8 · 800 étapes | 66,7 % | 1,54/2 |

Les pics observés pendant les entraînements évalués étaient de 4,57 Go pour le rang 4 et 4,58 Go pour le rang 8. Les durées étaient de 528 s et 641 s. Le détail des notes visuelles est dans [results/](results/). Pour recalculer les scores, exécuter `python src/scores.py`.

![Comparaison avant et après LoRA](results/demo_gradio.png)

## Organisation du dépôt

- [notebooks/](notebooks/) — données, modèle de base, entraînement, évaluation et démo.
- [src/](src/) et [configs/](configs/) — calcul des scores et paramètres des expériences.
- [data/](data/) — fiche, crédits et script de téléchargement des sources confirmées.
- [results/](results/) — notes et exemples.
- [demo/](demo/), [report/](report/) et [docs/](docs/) — application, rapport et documentation.
