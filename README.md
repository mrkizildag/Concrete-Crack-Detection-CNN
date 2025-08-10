# Concrete Crack Detection using Deep Learning

A comprehensive deep learning project for detecting cracks in concrete surfaces using Convolutional Neural Networks (CNNs). This repository implements both custom CNN architectures and pre-trained models to classify concrete images as cracked or uncracked, providing a foundation for automated infrastructure inspection systems.

## Project Overview

This project addresses the critical need for automated concrete crack detection in infrastructure monitoring. Traditional manual inspection methods are time-consuming, subjective, and often miss subtle structural issues. Our deep learning approach provides:

- **Automated Detection**: Classify concrete surfaces as cracked or uncracked with high accuracy
- **Model Comparison**: Benchmarking between custom CNN and pre-trained ResNet-18 architectures  
- **Real-world Application**: Foundation for deployment in safety and infrastructure inspection tools
- **Scalable Solution**: Designed for integration into mobile apps, embedded systems, or larger inspection workflows

## Dataset

**Concrete Crack Images for Classification**
- **Source**: [IBM Object Storage](https://s3-api.us-geo.objectstorage.softlayer.net/cf-courses-data/CognitiveClass/DL0321EN/data/images/concrete_crack_images_for_classification.zip) (IBM AI Engineering Professional Certificate)
- **Classes**: 2 (`Negative` - uncracked, `Positive` - cracked)
- **Total Images**: 40,000 (20,000 per class - perfectly balanced)
- **Image Specifications**: 227×227 pixels, `.jpg` format
- **Quality**: High-resolution real-world concrete surface images

## Key Features

- **Custom CNN Architecture**: Lightweight model designed specifically for concrete crack detection
- **Transfer Learning**: Implementation using pre-trained ResNet-18 for comparison
- **Comprehensive Evaluation**: Detailed performance metrics and model comparison
- **Production-Ready**: Code structure suitable for deployment and scaling
- **Reproducible Results**: Consistent methodology and clear documentation

## Repository Structure
```
├── README.md                        # Project documentation
├── requirements.txt                 # Python dependencies
├── .gitignore                       # Git ignore rules
├── data/                           # Dataset directory (created after download)
│   └── concrete_crack_images_for_classification/
│       ├── Positive/               # Cracked concrete images
│       └── Negative/               # Uncracked concrete images
└── notebooks/                      # Jupyter notebooks
    ├── concrete_classifier.ipynb    # Main implementation notebook
    └── model_comparison.ipynb            # Comparative analysis notebook
```
## Technologies Used

- **Deep Learning Framework**: PyTorch
- **Computer Vision**: torchvision, PIL
- **Data Analysis**: NumPy, pandas
- **Visualization**: Matplotlib
- **Model Architecture**: Custom CNN, ResNet-18 (pre-trained)

## Requirements

```python
torch
torchvision
pillow
matplotlib
pandas
numpy
h5py

```

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/concrete-crack-detection.git
   cd concrete-crack-detection
   ```
2. **Download the dataset**
   - The dataset will be automatically downloaded when running the notebooks
   - Alternatively, download manually from the provided IBM Object Storage link
3. **Run the Notebooks**
   - Make sure to use an environment that supports GPU usage.
   - Go through the notebook with step-by-step explanations and code.

## Usage

### Main Implementation
Open and run `concrete_crack_detection.ipynb` for the complete pipeline:
1. Dataset loading and preprocessing
2. Custom CNN model definition and training
3. Model evaluation and performance metrics

### Model Comparison Analysis
Run `model_comparison.ipynb` for detailed comparative analysis:
1. Side-by-side performance comparison
2. Custom CNN vs Pre-trained ResNet-18 benchmarking
3. Analysis of accuracy and Insights on transfer learning effectiveness

## Model Performance

The project implements two distinct approaches:

### Custom CNN
- Lightweight architecture designed for concrete crack detection
- Optimized for balance between accuracy and computational efficiency
- Suitable for edge deployment and mobile applications

### Pre-trained ResNet-18
- Transfer learning approach using ImageNet pre-trained weights
- Higher parameter count but potentially better feature extraction
- Benchmark for comparing custom architecture performance

*Detailed performance metrics and comparison charts are available in the notebooks.*

## Applications

This model can be integrated into:
- **Mobile Inspection Apps**: Real-time crack detection using smartphone cameras
- **Drone Surveys**: Automated infrastructure monitoring from aerial imagery  
- **IoT Systems**: Edge deployment for continuous structural health monitoring
- **Construction Quality Control**: Automated assessment during building processes
- **Maintenance Planning**: Prioritizing repair schedules based on crack severity

## Contributing

Contributions are welcome! Areas for improvement include:
- Additional model architectures (EfficientNet, Vision Transformers)
- Data augmentation strategies
- Deployment optimization (quantization, pruning)
- Integration with object detection for crack localization
- Mobile/web application development

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For questions, suggestions, or collaborations:
- GitHub Issues: Use the issue tracker for bug reports and feature requests
- Email: [mrkizildag@gmail.com]

---

*Built with ❤️ for safer infrastructure through AI*
