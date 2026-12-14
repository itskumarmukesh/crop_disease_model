# Data Card

## PlantVillage (staged, plain-background images)
- Source: https://github.com/spMohanty/PlantVillage-Dataset (also on Hugging Face as mohanty/PlantVillage)
- Primary papers: Hughes & Salathe (2015), arXiv:1511.08060 (data and license); Mohanty, Hughes, Salathe (2016), DOI 10.3389/fpls.2016.01419
- Size: sources disagree (54,305 to 54,309 images). Our own count after download: ___
- Content: 14 crop species, 26 diseases, 38 classes including healthy. Very unbalanced: the paper lists 5,507 images in the largest class (orange, huanglongbing) and 152 in the smallest (potato, healthy), about 36 times. Recheck after download.
- Variants: color, grayscale, segmented. We use color only.
- Capture: leaves removed from plants, placed on a grey or black paper sheet, photographed outdoors in natural light at US research stations, 4 to 7 photos per leaf, then cropped and rotated tip-up. Often called "lab" images, but it is a staged, plain background setup.
- Leaf grouping: leaf_id exists in the Hugging Face version; all photos of one leaf must stay in one split.
- License: CC BY-SA 3.0 Unported (Hughes & Salathe 2015), with the authors' clarification that algorithms trained on the data fall under the same license. Other sources disagree (a Zenodo copy says CC BY-SA 3.0 US; one downstream project claims CC0 for its copy); we follow the primary source and the stricter terms. Checked on 2026-12 08. We never re-upload the images.


## PlantDoc (field images)
- Source: https://github.com/pratikkayal/PlantDoc-Dataset (cropped classification version, train and test folders)
- Paper: Singh et al. (2020), CoDS-COMAD, DOI 10.1145/3371158.3371196
- Size: 2,598 images, 13 plant species, up to 17 disease classes (abstract). CHECK: count the class folders yourself.
- Capture: internet-scraped, manually annotated, real-world backgrounds.
- License: CC BY 4.0, which allows reuse with credit to the authors.

## Known limitations
- PlantVillage backgrounds are uniform, so high lab accuracy may not transfer to farms.
- PlantDoc is small, and its classes only partly match PlantVillage (mapping table in Phase 8).
- Kaggle "New Plant Diseases Dataset" is not used: it is augmented before splitting, so copies of one photo can sit in both train and validation.


Official color split: 54,305 images (43,596 train and 10,709 test).
Downloaded on: 2026-12-08, from the Hugging Face dataset repo mohanty/PlantVillage (data.zip, 2,184.7 MB).
Version: the repo's commit hash. In the notebook where you ran the file-size cell, run print(info.sha) (rerun that cell if the kernel restarted). Pinning a data version is as important as pinning library versions.
Local path: data/raw/plantvillage/. 
Leaf map: 40,328 entries

The dataset version :  9e97599868962bd0079b8db4b7f1efa9185fa1e7