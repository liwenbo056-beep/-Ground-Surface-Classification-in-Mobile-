# -Ground-Surface-Classification-in-Mobile-Dataset and Deep Learning Models for Ground Surface Classification
In this project, we generated a dataset that contains six different types of ground surfaces: carpet, tile, wood, brick, asphalt, and cement. Then, we used this dataset to train and evaluate our proposed ultra-lightweight model, MicroSurf-Net, while benchmarking it against baseline architectures like InceptionV3.

Details of the Generated Dataset
The dataset comprises images captured to preemptively identify terrain for mobile robots prior to physical wheel-ground interaction.

These images cover 6 distinct ground categories to evaluate control strategies under high-frequency vibration conditions.

The dataset partitioning maintains a strict mathematical distribution. For each classification, the exact validation and test set numbers are calculated by dividing the total sample count by 10.
Training and Testing
The images in the dataset were saved in RGB format, resized to an equivalent target size of 224x224, and preprocessed using Z-score normalization before being fed into the models.

The dataset was split into three sets: 80% for training, 10% for validation, and 10% for testing.

Our proposed MicroSurf-Net—which consists of 17 inverted residual blocks and a Global Average Pooling (GAP) head without deleting any deep layer structures—was trained alongside InceptionV3. To ensure a fair and rigorous experimental control baseline, the average training time per epoch was explicitly tracked and compared.

In the training process, the AdamW optimizer was employed with decoupled weight decay, alongside a CrossEntropyLoss function featuring a 0.05 label smoothing penalty.

The MicroSurf-Net achieved a high level of accuracy. Notably, it reached 99.33% accuracy with an ultra-low inference latency of 34.81 ms/img on the NVIDIA Jetson Orin NX, aided by a symmetric Test-Time Augmentation (TTA) strategy.

Throughout the training and testing stages, we used libraries such as PyTorch, Torchvision, OpenCV, Scikit-learn, Matplotlib, and NumPy.

The codes used for training each model with the dataset (including scripts for data augmentation like horizontal flipping and random cropping) can be accessed in the repository.

The evaluation codes that generate confusion matrices, classification reports, and metric visualizations (training_loss_acc.png) are included.

The final weights (final_sealed_model.pth) that achieved the best performance are saved automatically upon training completion.

Reference
The dataset and model architecture used in ground surface classification are presented here. If you are going to use our dataset and codes, please cite the following publication.

code：
@article{MicroSurfNet2026,
  title={MicroSurf-Net: Ultra-Lightweight Deep Learning Framework for Predictive Ground Surface Classification},
  author={Your Name},
  journal={Target Journal Name},
  volume={},
  pages={},
  year={2026}
}
