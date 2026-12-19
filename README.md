# Graph-based Feature Learning from Image Markers (GFLIM)

Code of the paper *"Graph-based feature learning from image markers"* (CIARP 2023).

GFLIM extends FLIM (Feature Learning from Image Markers) to general image graphs. It allows a non-strict kernel shape and uses the adjacency relation between nodes to extract feature vectors based on the neighbors' features. GFLIM is a lightweight graph-based CNN trained with little supervision. It runs on superpixel graphs, which give higher-level features than pixels and reduce information redundancy. The feature extraction is independent of how the graph is built, so it is not restricted to superpixel graphs.

<img src="imagesReadme/GFLIM_diagram.jpg" width="800" alt="GFLIM pipeline">

Like FLIM, GFLIM estimates the kernels layer by layer. If a layer is retrained, only the following layers are affected, and layers can be added or removed without changing the previous ones. The pipeline is:

1. The user draws foreground/background markers on a few training images.
2. A graph is computed for each marked image with a superpixel method (e.g., DISF).
3. Initial kernels are computed for each graph from the *k* most similar neighbors of the marked nodes.
4. Representative kernels are selected by clustering (e.g., K-means or DBSCAN).
5. The user can choose the most suitable kernels by looking at their object probability maps (saliency maps).
6. To add another layer, GFLIM applies the learned kernels to the previous layer's output and repeats the process.

Our results show that GFLIM outperforms FLIM and produces detections competitive with deep models, with an architecture thousands of times smaller in number of parameters.

## Requirements

- C compiler (GCC) and CMake
- CBLAS and LAPACK
- OpenMP
- Python 3, pip, and pipenv (for PyIFT)

## Building

`make.sh` installs PyIFT and compiles GFLIM:

```shell
bash make.sh
```

The executable is written to `bin/GFLIM`.

## Usage

```
./bin/GFLIM --graph <image_dir> <labels_dir> <graph_dir> [<initial_seeds> <final_spx>]
./bin/GFLIM --seeds <graph_dir> <seeds_dir> <labels_dir> <out_seeds_dir>
./bin/GFLIM --train <orig_dir> <arch_path> <seeds_dir> <model_dir> <layers> [<labels_dir> <write_img>]
./bin/GFLIM --extract <orig_dir> <arch_path> <seeds_dir> <model_dir> <layers> [<labels_dir> <write_img>]
./bin/GFLIM --select <orig_dir> <seeds_dir> <model_dir> <layer> <kernels_list> [<labels_dir> <write_img>]
./bin/GFLIM --activations <source_dir> <destination_dir> [<labels_dir>]
./bin/GFLIM --graph_to_mimg <graph_dir> <mimg_dir> <labels_dir>
```

- `--graph`: computes DISF superpixel graphs, saving the pixel-to-superpixel maps in `labels_dir` and the graphs in `graph_dir`.
- `--seeds`: converts pixel markers into graph markers.
- `--train` / `--extract`: trains a model or extracts features. `layers` is a list such as `1,2,3`.
- `--select`: keeps only the chosen kernels of a layer.
- `--activations`: converts `.mimg` or `.json` outputs into activation images.

The architectures used in the paper are in [`architectures/`](architectures). [`decoder/user_guided_decoder.py`](decoder/user_guided_decoder.py) turns the feature maps into one saliency map per image.

## Cite

If this work was useful for your research, please cite our paper:

```bibtex
@InProceedings{barcelos2023graph,
  title={Graph-based feature learning from image markers},
  author={Barcelos, Isabela Borlido and Jo{\~a}o, Leonardo de Melo and do Patroc{\'\i}nio Jr, Zenilton K. G. and Kijak, Ewa and Falc{\~a}o, Alexandre Xavier and Guimar{\~a}es, Silvio Jamil F.},
  booktitle={26th Iberoamerican Congress on Pattern Recognition (CIARP)},
  year={2023},
  publisher={Springer International Publishing},
  address={Cham}
}
```
