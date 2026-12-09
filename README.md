# Parasite egg detection and classification

Once an egg has been located, how reliably can the classifier identify it from the crop?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## Recognition after cropping

The crop classifier reached **macro-F1 0.9776 on 1,655 validation crops** (cell 29). The normalized confusion matrix shows which classes were confused after a crop was supplied. An end-to-end detector score would also count missed and spurious boxes.

![Rows are normalized by true crop class. Off-diagonal cells identify classes confused by the classifier after cropping.](figures/crop-confusion.png)

Rows are normalized by true crop class. Off-diagonal cells identify classes confused by the classifier after cropping.

## How it works

I worked with microscopy images from the parasite-egg challenge and labeled crops from Chula-ParasiteEgg-11. The crop labels support classifier evaluation, while full images are used to exercise detection.

YOLOv8 proposes locations in a microscopy image. EfficientNet-B3 classifies the cropped regions, with stochastic weight averaging used for the reported classifier checkpoint. Cropping success and recognition quality are distinct stages of the pipeline.

```mermaid
flowchart TD
    n0["Microscopy image"]
    n1["YOLOv8 candidate boxes"]
    n2["Extract crops"]
    n3["EfficientNet-B3"]
    n4["Egg class"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Challenge brief

Kaggle points to a separate Chula Parasite training dataset and supplies test images acquired under different conditions, including unfamiliar classes and background regions. The competition metric is macro-F1. The validation result below measures classification of labeled crops.

The notebook submits one filename and label per test image. Detection is an intermediate step that selects a region for classification. A missed egg can therefore spoil the image-level answer even if the classifier would have recognized the correct crop. Macro-F1 gives each class equal weight in the competition score.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-season-6-parasite-eggs) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-season-6-parasite-eggs/data)

- [Chula Parasite training dataset](https://www.kaggle.com/datasets/macharning/chula-parasite-dataset)

## Run the project

Obtain the competition files and Chula-ParasiteEgg-11 archive. Set the paths used in the training and detector sections, then run on a GPU. Read the crop evaluation before running whole-image detection.

[Main notebook](notebooks/main.ipynb)

Archived source: `SPAI_lv2_YOLO_parasite_final .ipynb`. Cell numbers refer to the saved notebook order.
