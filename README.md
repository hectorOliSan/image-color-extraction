# Image Color Extraction

- Extract dominant colors from any image
- Uses KMeans clustering algorithm for accurate color grouping
- Visualize the resulting color palette with Matplotlib
- Interactive Jupyter Notebook workflow
- Simple and lightweight setup

![Image Color Extraction Cover](public/cover.png)


## Requirements

- Python 3.8 or newer
- `pip` (Python package manager)

## Installation

1. Clone the repository or download the project files.

```bash
git clone git@github.com:hectorOliSan/image-color-extraction.git
```

2. Create a virtual environment:

```bash
python -m venv .venv
```

3. Activate the virtual environment:

```bash
source .venv/bin/activate     # Linux/macOS
.venv\Scripts\activate        # Windows
```

4. Install the dependencies:

```bash
pip install -r requirements.txt
```

## Project Structure

```
image-color-extraction/
├── public/              # Static assets (cover image)
├── main.ipynb           # Jupyter Notebook with the extraction logic
├── requirements.txt     # Project dependencies
├── .gitignore
└── README.md
```

### Dependencies

- `numpy`: Array manipulation for pixel data
- `matplotlib`: Color palette visualization
- `Pillow`: Image loading and processing
- `scikit-learn`: KMeans algorithm for color clustering

## Usage

1. Open the Jupyter Notebook:

```bash
jupyter notebook main.ipynb
```

2. Run all cells sequentially. The notebook will:
   - Load the image (replace `example-img.jpg` with any image of your choice)
   - Reshape the pixel data into a flat array
   - Apply KMeans clustering to find the dominant colors
   - Display the extracted color palette

## Output

The notebook renders the image and a color palette showing the most dominant colors,
displayed directly in the notebook output using Matplotlib.
