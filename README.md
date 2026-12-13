# Video Denoising Optimization

Companion notebooks for a study comparing spatial, temporal, and DCT-based video denoising. The study examines how the methods trade off noise removal, detail and color preservation, and processing time.

[Read the paper in IJARSE, May 2024](https://www.ijarse.com/ADMIN/admin/postimages/images/fullpdf/1715421667_GU294.pdf).

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `pre_processing.ipynb` | Prepare video inputs. |
| `spatial_colab.ipynb` | Run spatial filtering experiments. |
| `temporal_colab.ipynb` | Run temporal filtering experiments. |
| `DCT_transform_domain_colab.ipynb` | Run frequency-domain denoising experiments. |
| `performance_metrics_no_GPU_acceleration.ipynb` | Inspect the evaluation workflow without GPU acceleration. |
| `performance_metrics+GPU_acceleration.ipynb` | Inspect the GPU-accelerated evaluation workflow. |

The notebooks were developed in Google Colab. Start with the [reference videos](https://drive.google.com/drive/folders/1cDztznmIpzVRsU2UnCS_iwbYWQEyBwW3?usp=sharing) and check the input paths in the notebook you want to run.
