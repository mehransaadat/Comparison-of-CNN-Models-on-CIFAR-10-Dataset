# Comparison of CNN Models on CIFAR-10 Dataset
This Markdown file contains a comparative analysis of performance of three convolutional neural network (CNN) architectures (AlexNet, VGG16-BN, and ResNet) applied to CIFAR-10 dataset. The comparison is performed using the three Jupyter Notebooks mentioned: the `alexnet_dataset.ipynb`contains an adaptation of AlexNet tailored for CIFAR-10, the `VGG16_Dataset.ipynb` contains VGG16 with Batch Normalization modified for technology available in 2025, and the `resnet_dataset.ipynb` consists of ResNet with residual Blocks. Each of these models were trained for 5 epochs on the CIFAR-10 dataset (50k Training Images, 10k Test Images, 10 Class Labels).

Key training details from the notebooks:
---
* Dataset: CIFAR-10 (images have been normalized by averaging values of 0.4914, 0.4822 and 0.4465 for all three channels, respectively); standard deviations of the data were 0.2023, 0.247, 0.1994, 0.243, 0.2010, and 0.261 for the same channels.



* Data Augmentation: Randomly cropping; horizontally flipping; performing random erasing for VGG16.



* Optimizer: SGD with momentum, using a value of 0.9; Weight Decay value of 5e-4 or 0.001.



* Scheduler: OneCycleLR for both AlexNet and VGG16; no scheduler has been specified for ResNet.



* Loss Function: CrossEntropyLoss with a label Smoothing of 0.1 for both AlexNet and VGG16; a standard CrossEntropyLoss was used for ResNet.



* Batch Sizes Used: Batch Size of 128 was used for AlexNet and 256 for VGG16, while a Batch Size of 16 was used for ResNet.



* Hardware Used: GPU (CUDA), which supports Mixed Precision with VGG16.



* Evaluation Metrics: Validation Accuracy (used as validation metrics) calculated by running through the Test Set of each Model trained using Notebook.
---
## Model Architectures Summary
* AlexNet Variant: A version of the original network with smaller kernels (5 x 5 and 3 x 3), uses 5 conv layers, 3 max pools and 3 fully connected layers (with dropout = .5) for a total of ~60M parameters. 

* *GG16-BN: The network consists of 13 convolutional layers in a 5-block architecture; BatchNorm and ReLU activation functions used throughout. A classifier with a single hidden FC layer (512 units); dropout has been applied (total ~138M parameters). 

* ResNet: Utilizes several residual blocks and shortcuts to obtain a 50 layer configuration with layers [3,4,6,3]; uses 7x7 convolution to begin the model then max-pooling and average pooling for end of model followed by FC output; total ~23 million parameters.
---
## Performance Comparison
The table below shows the validation accuracy (on the CIFAR-10 test set) for each epoch and the best accuracy achieved after 5 epochs. Note: For VGG16, the Epoch 5 validation accuracy was not fully captured in the output (training was interrupted at 93% progress with train acc ~71.40%), so the best recorded is from Epoch 4.

### Performance Comparison on CIFAR-10 (Validation Accuracy)

| Model      | Epoch 1     | Epoch 2     | Epoch 3     | Epoch 4     | Epoch 5              | Best Accuracy |
|------------|-------------|-------------|-------------|-------------|----------------------|---------------|
| AlexNet   | 28.64%     | 47.79%     | 57.28%     | 65.37%     | 68.03%              | **68.03%**   |
| VGG16-BN  | 50.63%     | 58.99%     | 62.93%     | 69.62%     | N/A (interrupted)   | **69.62%**   |
| ResNet    | 53.42%     | 65.52%     | 72.72%     | 78.20%     | 78.40%              | **78.40%**   |
---
## Key Observations
* Speed of Convergence: VGG16-BN has the strongest start (50.63% on Epoch 1) due to the advantages of Batch Normalization and mixed precision, therefore it outperformsAlexNet early on. However, ResNet quickly closes this gap and eventually surpasses VGG16-BN and AlexNet by Epoch 3 due to residual connections which allow ResNet to train deeper without having to deal with vanishing gradients.



* Best Performance out of the Models: ResNet's depth allows for a higher accuracy (78.40%). VGG16-BN's accuracy (69.62%) is slightly higher than that of AlexNet's (68.03%) as well due to VGG16 having a greater number of layers and Batch Normalization opportunities for stabilizing the networks.



* Efficiency of Training Each Model: AlexNet and VGG16 both utilize larger batch sizes (128/256) and OneCycleLR to increase their speed of epochs, running approximately 22-25 seconds each epoch using a GPU. By using a smaller batch size (16), ResNet is not as efficient because it has to train for a longer time (~12 mins/epoch) with a total training time of approximately 1 hour for 5 epochs.



* Overfitting/Generalization of Each Model: All models, including ResNet, have shown steady improvement over time, but ResNet has the fewest signs of nearing stopping. Both VGG16 and AlexNet have used label smoothing for more regularization and generalization ability.
--- 
## Conclusion
After 5 Epochs of Training, ResNet Exhibits Superior Performance to Both Vgg16-bn and AlexNet on CIFAR-10. This Attests to the "Residual Learning" Concept's Benefit on Deep Networks As Compared To Networks Without Residual Learning. Vgg16-bn Has Proven To Be A Solid Baseline Network And Batchnorm Methods Helped To Achieve A Persistent Rate Of Convergence Between Bayesian Regressor And Other Models; However, Due to AlexNet's Shallow Depth It Lags Behind Vgg16-bn In Overall Performance. Thus, For Any Production Deployment Where Accuracy Is Essential; ResNet Should Be Preferred Over Either Vgg16 bn Or Alexnet If No Further Training (More Than 100 EPOCHS as suggested in the VGG Code) Is Performed Then Both Networks Will Have Lesser Yearly Profit Margins Than ResNet. Data was obtained directly from "Notebook Output December 15, 2025".