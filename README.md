# HelmNet: Workplace Helmet Classification

This computer-vision project develops a binary image-classification workflow for recognizing whether a worker is wearing a safety helmet. The notebook describes a dataset of 631 labeled images across the two classes and explores preprocessing and model evaluation.

## Project contents

- `HelmNet_Full_Code.html` - rendered notebook with the analysis, code, and saved outputs.
- `HelmNet_Full_Code.ipynb` - interactive notebook with editable code and saved outputs.
- `Labels_proj.csv` - image-class label data.

The original `images_proj.npy` array is not included. A compressed archive was tested, but it remained above GitHub's 50 MB file-size warning threshold. The notebook's image-loading and training steps therefore require the original image array from its authorized source.

## Running the notebook

Open the `.ipynb` file in Jupyter to inspect or run the code. The HTML file is a static reference for the executed notebook. Re-running cells requires the original image array from its authorized source, the notebook dependencies, and updating paths for your environment.

## Limitations

This is a small educational dataset and prototype, not a safety-monitoring system. Lighting, camera angles, occlusion, and differences between training images and real workplaces can affect predictions. No dataset-source license is included; check the source terms before reuse.
