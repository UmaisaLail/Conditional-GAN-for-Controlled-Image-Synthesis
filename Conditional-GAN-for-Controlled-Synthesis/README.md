pix2pix-anime-colorization/
│
├── notebook/
│   └── pix2pix_anime.ipynb              # Main notebook for training, validation, and inference (Kaggle-ready)
│
├── assets/
│   ├── sketch1.png                      # Example input sketch (grayscale)
│   ├── generated1.png                   # Model-generated colorized output
│   ├── real1.png                        # Ground truth colored image
│   └── app_demo.png                     # Screenshot of Gradio demo interface
│
├── checkpoints/
│   ├── best_generator.pth               # Best generator model (based on validation loss)
│   ├── best_discriminator.pth           # Best discriminator model
│   ├── gen_epoch_10.pth                 # Saved checkpoint at epoch 10
│   ├── gen_epoch_20.pth                 # Saved checkpoint at epoch 20
│   ├── gen_epoch_30.pth                 # Saved checkpoint at epoch 30
│   ├── gen_epoch_40.pth                 # Saved checkpoint at epoch 40
│   └── gen_epoch_50.pth                 # Final trained model checkpoint
│
├── results/
│   ├── loss_plots.png                   # Generator & discriminator loss curves
│   └── results.png                      # Visual comparison (input vs output vs ground truth)
│
├── data/                                # Dataset directory (Kaggle: anime-sketch-colorization-pair)
│   ├── train/                           # Training dataset
│   └── val/                             # Validation dataset
│
├── requirements.txt                     # Python dependencies (PyTorch, torchvision, etc.)
├── README.md                            # Project documentation (overview, setup, results)
└── .gitignore                           # Files/folders excluded from version control