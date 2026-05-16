# CNN Models on CIFAR-10 (32x32)

This project trains and evaluates multiple CNN architectures on the CIFAR-10 dataset using PyTorch. The implementations are provided as Jupyter notebooks for each model.

## Models

- LeNet
- AlexNet
- ZFNet
- VGG16
- ResNet18
- GoogleLeNet (Inception)
- MobileNet
- ConvNeXT Tiny
- ConvNeXT Base

## Dataset

The notebooks use CIFAR-10. By default, they download the dataset if it is not present.

- Expected data directory: image_size_32/data
- CIFAR-10 folder: image_size_32/data/cifar-10-batches-py

If a notebook points to a different data path, update the `root` argument in the CIFAR-10 dataset cell to `./data` when running from the image_size_32 folder.

## Setup

```bash
pip install -r requirements.txt
```

## How to run

1. Open any notebook in image_size_32.
2. Run all cells from top to bottom.
3. Training metrics and plots will be produced inside the notebook.

## Results (Best Test Accuracy)

| Model | Best Epoch | Best Test Accuracy | Notebook |
| --- | ---: | ---: | --- |
| LeNet | 6 | 72.73% | [image_size_32/LeNet.ipynb](image_size_32/LeNet.ipynb) |
| AlexNet | 53 | 79.25% | [image_size_32/AlexNet.ipynb](image_size_32/AlexNet.ipynb) |
| ZFNet | 16 | 67.84% | [image_size_32/ZFNet.ipynb](image_size_32/ZFNet.ipynb) |
| VGG16 | 150 | 78.91% | [image_size_32/VGG16.ipynb](image_size_32/VGG16.ipynb) |
| ResNet18 | 147 | 76.29% | [image_size_32/ResNet18.ipynb](image_size_32/ResNet18.ipynb) |
| GoogleLeNet | 117 | 91.66% | [image_size_32/GoogleLeNet.ipynb](image_size_32/GoogleLeNet.ipynb) |
| MobileNet | 149 | 75.62% | [image_size_32/MobileNet.ipynb](image_size_32/MobileNet.ipynb) |
| ConvNeXT Tiny | 24 | 62.16% | [image_size_32/ConvNeXT_tiny.ipynb](image_size_32/ConvNeXT_tiny.ipynb) |
| ConvNeXT Base | 14 | 62.61% | [image_size_32/ConvNeXT_base.ipynb](image_size_32/ConvNeXT_base.ipynb) |

## Notes

- The notebooks set `CUDA_VISIBLE_DEVICES='2'`. Change or remove this line if you want to use a different GPU or CPU.
- Each notebook sets `torch.manual_seed(1)` for reproducibility.

## Project structure

```
.
├── image_size_32/
│   ├── AlexNet.ipynb
│   ├── ConvNeXT_base.ipynb
│   ├── ConvNeXT_tiny.ipynb
│   ├── GoogleLeNet.ipynb
│   ├── LeNet.ipynb
│   ├── MobileNet.ipynb
│   ├── ResNet18.ipynb
│   ├── VGG16.ipynb
│   ├── ZFNet.ipynb
│   └── data/
└── requirements.txt
```

## License

MIT. See LICENSE.
