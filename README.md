# Comparaison de modèles de détection d’objets pour ADAS

> 🚧 **Projet en cours de développement.** Le pipeline de benchmark n’est pas encore implémenté : les commandes et le tableau de résultats ci-dessous décrivent l’objectif visé, pas un état actuel. Voir [Avancement](#avancement).

Ce projet a pour but de comparer YOLOv8, RF-DETR et SAM2 pour la détection d’objets (piétons, véhicules) dans un contexte ADAS, avec une optimisation pour un edge device (Raspberry Pi 4 ou Jetson Nano). Les données proviennent de KITTI et de séquences synthétiques générées avec le simulateur CARLA.

## Avancement
- [x] Génération de données synthétiques avec CARLA (`src/carlaset.py`) : véhicule ego en autopilote avec caméra RGB, caméra de segmentation sémantique (palette CityScapes) et capteurs de collision, de franchissement de ligne et d’obstacles
- [ ] Prétraitement KITTI / CARLA (`src/preprocessing.py`)
- [ ] Inférence YOLOv8, RF-DETR, SAM2 (`src/inference.py`)
- [ ] Évaluation : mAP, latence, mémoire (`src/evaluate.py`)
- [ ] Optimisation edge : export ONNX, quantification INT8 (`src/optimize.py`)
- [ ] Inférence sur Raspberry Pi / Jetson (`setup_edge.md`)
- [ ] Visualisation des résultats et démo (`src/visualize.py`)

## Génération de données CARLA (disponible)
![Caméra RGB (gauche) et segmentation sémantique CityScapes (droite) dans CARLA](docs/demo/carla_rgb_seg.gif)

*Gauche : caméra RGB du véhicule ego. Droite : caméra de segmentation sémantique au même instant (palette CityScapes).*

Avec un serveur CARLA lancé sur `localhost:2000` (voir [Téléchargements](#téléchargements)) :
```bash
python src/carlaset.py
```
Les images RGB sont écrites dans `tutorial/output/` et les masques de segmentation dans `tutorial/new_sem_output/`. Ces dossiers ne sont pas versionnés (plusieurs Go) : relancez le script pour générer vos propres séquences.

## Téléchargements
### 1. Simulateur CARLA (requis pour `carlaset.py`)
1. Télécharger une release packagée (Windows `.zip` ou Linux `.tar.gz`, ~20 Go une fois extraite) depuis la [page des releases CARLA](https://github.com/carla-simulator/carla/releases), par exemple 0.9.15.
2. Extraire l’archive, puis lancer le serveur :
   - Windows : `CarlaUE4.exe`
   - Linux : `./CarlaUE4.sh`
3. Installer le client Python **de la même version que le serveur** :
   ```bash
   pip install carla==0.9.15
   ```
   Si aucune wheel n’existe pour votre version de Python, installer celle fournie dans l’archive : `pip install PythonAPI/carla/dist/carla-*.whl`.

Prérequis : GPU dédié avec au moins 6 Go de VRAM recommandé.

### 2. Dataset KITTI (pour les étapes à venir)
1. Créer un compte sur le [site KITTI](https://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=2d) (inscription gratuite, usage non commercial).
2. Télécharger depuis la page *2D Object Detection* :
   - `data_object_image_2.zip` : images couleur gauches (~12 Go)
   - `data_object_label_2.zip` : annotations (~5 Mo)
3. Extraire dans `data/raw/kitti/` :
   ```
   data/raw/kitti/
   ├── training/image_2/   training/label_2/
   └── testing/image_2/
   ```

### 3. Poids des modèles (pour les étapes à venir)
| Modèle  | Installation | Poids |
|---------|--------------|-------|
| YOLOv8  | `pip install ultralytics` | Téléchargés automatiquement au premier appel de `YOLO("yolov8n.pt")` |
| RF-DETR | `pip install rfdetr` | Téléchargés automatiquement à la première instanciation de `RFDETRBase()` |
| SAM2    | `git clone https://github.com/facebookresearch/sam2 && cd sam2 && pip install -e .` | `cd checkpoints && ./download_ckpts.sh` (ou via Hugging Face : `facebook/sam2-hiera-tiny`) |

## Utilisation prévue
Ces scripts ne sont pas encore implémentés :
- Prétraitement : `python src/preprocessing.py --dataset kitti`
- Inférence : `python src/inference.py --model yolo --input data/raw/sample.jpg`
- Inférence edge : `python src/edge_inference.py --model yolo --camera usb`
- Évaluation : `python src/evaluate.py --models all`

## Résultats
À venir. Le tableau sera rempli avec les mesures réelles une fois l’évaluation implémentée.

| Modèle   | mAP@0.5 | Temps d’inférence (ms) | Mémoire (Mo) | FPS (Edge) |
|----------|---------|------------------------|--------------|------------|
| YOLOv8n  | —       | —                      | —            | —          |
| RF-DETR  | —       | —                      | —            | —          |
| SAM2     | —       | —                      | —            | —          |

## Licence
MIT
