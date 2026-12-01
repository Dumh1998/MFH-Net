## Overview

**[2026-11-26]**  We are delighted to share that our paper, **"[MFH-Net: The First Modality-Frequency-Hierarchical Progressive Fusion Network for Optical-SAR Multimodal Flood Inundation Extraction](https://ieeexplore.ieee.org/document/11816472/authors#authors)"**, has been successfully accepted by the **IEEE Transactions on Geoscience and Remote Sensing (TGRS 2026)!** 🎉🎉🎉

**[2025-11-10]**  **We have officially released our core code and dataset for public access**.🔥🔥🔥


## AWCA-Net
![Figure3](https://github.com/user-attachments/assets/bd3de163-3feb-4b41-a2ff-5fb6e8eee00a)


## Data Structure

Please prepare the dataset in the following structure:

```
├── Train
│   ├── A
│   │   └── tif/png (input image of T1)
│   ├── B
│   │   └── tif/png (input image of T2)
│   └── label
│       └── tif/png (binary change mask)
├── Val
│   ├── A
│   │   └── tif/png (input image of T1)
│   ├── B
│   │   └── tif/png (input image of T2)
│   └── label
│       └── tif/png (binary change mask)
├── Test
│   ├── A
│   │   └── tif/png (input image of T1)
│   ├── B
│   │   └── tif/png (input image of T2)
│   └── label
│       └── tif/png (binary change mask)
```


## Citation
**If you find our work useful, please consider citing our paper:**

```
Du M, Shao Z, Xiao X, et al. MFH-Net: The First Modality-Frequency-Hierarchical Progressive Fusion Network for Optical-SAR Multimodal Flood Inundation Extraction[J].
IEEE Transactions on Geoscience and Remote Sensing, doi: 10.1109/TGRS.2026.3758414.
```

```bibtex
@ARTICLE{11816472,
  author={Du, Menghao and Shao, Zhenfeng and Xiao, Xiongwu and Wang, Jinyang and Wang, Qingpeng and Balz, Timo and Yuan, Junsong and Li, Deren},
  journal={IEEE Transactions on Geoscience and Remote Sensing}, 
  title={MFH-Net: The First Modality-Frequency-Hierarchical Progressive Fusion Network for Optical-SAR Multimodal Flood Inundation Extraction}, 
  year={2026},
  volume={},
  number={},
  pages={1-1},
  keywords={Floods;Specific absorption rate;Synthetic aperture radar;Modeling;Remote sensing;Educational institutions;Frequency;Modules (abstract algebra);Monitoring;Signal detection;Modality-Frequency-Hierarchical progressive fusion;Optical-SAR fusion;flood inundation extraction;hierarchical multi-interaction;remote sensing},
  doi={10.1109/TGRS.2026.3758414}}
