# Summary

- Dataset: CrackSeg9k
- Task: segmentation
- Images: 9159
- Annotations: 29024
- Classes: 1 (crack)

## Notes

- 3,802 of the 9,159 images come from images in other LRDDB packages: tiles cut from 442 Crack500 photos (3,126), tiles cut from GAPs384 images (383), and whole CrackTree260 (175) and CFD (118) images resized to 400x400. Each was confirmed by locating it in its source image. LRDDB image totals count them in those packages. Another 78 files are byte-identical copies of other files in the package, so this package adds 5,279 unique images. UDTIRI-Crack holds 577 crops of the DeepCrack photos in this package; LRDDB image totals count those here.
- The release also has sub-sets with no LRDDB package: DeepCrack (443), Rissbilder (2,736), Volker (427), Ceramic (100), small masonry sets (240) and 1,411 non-crack images. The paper's table attributes the non-crack images to SDNET2018, but their file names follow the noncrack convention of khanhha/crack_segmentation, so their origin is unconfirmed and they are not counted as an overlap.
- Countries are assigned by source dataset from the file-name prefixes. They give the curation or primary capture origin, not per-image geotags. Germany, 3,546 images: GAPs384 (383, German roads), plus Rissbilder (2,736) and Volker (427), from Bauhaus-Universität Weimar collections merged in khanhha/crack_segmentation (individual capture locations are not documented). United States, 3,126: Crack500. China, 736: CFD (118), CrackTree200 (175) and DeepCrack (443; curated at Wuhan University, though it includes third-party and web-sourced images). Netherlands, 240: the masonry sets (buildings in Groningen, as well as internet photos). Brazil, 100: Ceramic (University of Pernambuco). The 1,411 non-crack images have no confirmed source country and are omitted from the country list.
- The labels are in Final_Masks/Masks. Final_Masks/Heads has the same file names but different content and is not the label set.
- Cracks on walls, ceramic and masonry map to crack, as in SDNET2018 and Concrete Crack Images.
