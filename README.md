# Image Processing with Python

This repository contains examples of basic image processing using Python and the Pillow library. It demonstrates how to load an image, apply color conversion, filters, transformations, and save results.

## What is included

- `main.py` — placeholder for Python image-processing scripts.
- `pd.ipynb` — Jupyter notebook with working examples of:
  - loading images with `PIL.Image`
  - converting to grayscale
  - inverting colors
  - solarizing and equalizing images
  - resizing and flipping
  - rotating and transposing
  - cropping
  - applying blur, sharpen, edge detection, emboss, and smoothing filters

## Dependencies

- Python 3.8+
- Pillow

## Installation

1. Create a virtual environment (recommended):

```bash
python -m venv venv
```

2. Activate the environment:

- Windows:
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- macOS / Linux:
  ```bash
  source venv/bin/activate
  ```

3. Install Pillow:

```bash
pip install Pillow
```

## Running the notebook

Open `pd.ipynb` in Jupyter Notebook or JupyterLab to run the image-processing examples interactively.

```bash
jupyter notebook pd.ipynb
```

## Example image-processing tasks

### Load an image

```python
from PIL import Image
image = Image.open('leon.jpg')
```

### Convert to grayscale

```python
gray = image.convert('L')
```

### Invert colors

```python
from PIL import ImageOps
neg = ImageOps.invert(image.convert('RGB'))
```

### Resize and transform

```python
image2 = image.resize((500, 300))
horflip = ImageOps.mirror(image2)
verflip = ImageOps.flip(horflip)
```

### Rotate and crop

```python
r2 = image2.rotate(45, expand=True)
crp = image.crop((453, 29, 1310, 773))
crp.save('crp_image.jpg')
```

### Apply filters

```python
from PIL import ImageFilter
b1 = image2.filter(ImageFilter.BoxBlur(4))
b2 = image2.filter(ImageFilter.SHARPEN)
edge = gray.filter(ImageFilter.FIND_EDGES)
```

## How to extend

- Add new preprocessing steps such as contrast adjustment, brightness change, or color enhancement.
- Combine operations into custom functions or scripts in `main.py`.
- Use OpenCV for more advanced computer vision workflows.
- Save processed image outputs and compare before/after results.

## Notes

- Pillow is a powerful and easy-to-use library for common image-processing tasks.
- This repository is a good starting point for learning image transformations and filters with Python.
