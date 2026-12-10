# CrackSeg9k

## Overview

CrackSeg9k is a crack segmentation collection of 400x400 images merged and refined from ten datasets covering pavement, concrete, masonry, and ceramic surfaces, including 1,411 non-crack images.

- Task: segmentation
- Images: 9159
- Annotations: 29024
- Classes: 1 (crack)
- Annotation format: paired binary masks

## Notes

- About 3,800 of the 9,159 images are re-cropped 400x400 copies of images from other LRDDB datasets, counted by file-name prefix: Crack500 (3,126), GAPs384 (383), CrackTree (175) and CFD (118). Image totals across LRDDB count these twice. Because the images are re-cropped, they cannot be matched by file hash.
- The release also has sub-sets with no LRDDB package: DeepCrack (443), Rissbilder (2,736), Volker (427), Ceramic (100), small masonry sets (240) and 1,411 non-crack images. The paper's table attributes the non-crack images to SDNET2018, but their file names follow the noncrack convention of khanhha/crack_segmentation, so their origin is unconfirmed and they are not counted as an overlap.
- Countries are assigned by source dataset from the file-name prefixes. They give the curation or primary capture origin, not per-image geotags. Germany, 3,546 images: GAPs384 (383, German roads), plus Rissbilder (2,736) and Volker (427), from Bauhaus-Universität Weimar collections merged in khanhha/crack_segmentation (individual capture locations are not documented). United States, 3,126: Crack500. China, 736: CFD (118), CrackTree200 (175) and DeepCrack (443; curated at Wuhan University, though it includes third-party and web-sourced images). Netherlands, 240: the masonry sets (buildings in Groningen, as well as internet photos). Brazil, 100: Ceramic (University of Pernambuco). The 1,411 non-crack images have no confirmed source country and are omitted from the country list.
- The labels are in Final_Masks/Masks. Final_Masks/Heads has the same file names but different content and is not the label set.
- Cracks on walls, ceramic and masonry map to crack, as in SDNET2018 and Concrete Crack Images.

## Source Dataset

- Download: https://doi.org/10.7910/DVN/EGIEBY
- Homepage: https://github.com/Dhananjay42/crackseg9k
- Paper: https://doi.org/10.1007/978-3-031-25082-8_12

## Authors

Shreyas Kulkarni, Shreyas Singh, Dhananjay Balakrishnan, Siddharth Sharma, Saipraneeth Devunuri, Sai Chowdeswara Rao Korlapati

## License

The Harvard Dataverse record is released under CC0 1.0. The collection merges ten source datasets, whose own terms may still apply to their images; DeepCrack, for example, is restricted to non-commercial research and education.

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
