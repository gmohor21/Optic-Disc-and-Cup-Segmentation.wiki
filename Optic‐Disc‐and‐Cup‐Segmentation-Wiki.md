Welcome to the Optic-Disc-and-Cup-Segmentation wiki!

This wiki serves as a central repository for documenting additional information about the project, including architecture decisions, design documents, and user guides.

## Architecture

### Model Architecture

The project utilizes a U-Net architecture for segmenting the optic disc and cup from fundus images. The U-Net model consists of an encoder and a decoder part, with skip connections between the corresponding encoder and decoder blocks.

The encoder part is responsible for capturing the context in the image, while the decoder part is responsible for the precise localization of the optic disc and cup. The model uses convolutional blocks with batch normalization and ReLU activation functions. The decoder part employs transposed convolutions for upsampling and concatenates the features from the corresponding encoder block (skip connections).

For more details on the model architecture, please refer to the Model Architecture page.

## Design Decisions

### Loss Function and Evaluation Metrics

The model is trained using a custom loss function called BCE-Jaccard loss, which combines the binary cross-entropy loss and the Jaccard loss. The Intersection over Union (IoU) metric is used to evaluate the model's performance during training.

After training, the model is evaluated using the Dice coefficient metric for both the optic disc and cup segmentation tasks.

For more information on the loss function and evaluation metrics, please refer to the Loss Function and Evaluation page.

## User Guides

### Installation and Setup

To set up the project locally, follow the instructions in the Installation Guide.

### Usage

For detailed instructions on how to use the trained model for inference or how to retrain the model on a new dataset, please refer to the Usage Guide.

### Contributing

If you're interested in contributing to the Optic Disc and Cup Segmentation project, please follow the guidelines outlined in the Contributing Guide.

### Additional Resources

 - Project Repository
 - README