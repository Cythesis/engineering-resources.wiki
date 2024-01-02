## Training Custom Dataset

### 1. Create a virtual environment:
```cmd
conda create -n yolov7_custom python=3.9
conda activate yolov7_custom
```

### 2. Obtain images

Download your images from your source of choice, alternatively, scrape the image of the web. To scrape the images first install simple image download:

```cmd
pip install simple_image_download==0.4
```

Then create a new python script and run:

```python
from simple_image_download import simple_image_download as simp
response = simp.simple_image_download
keywords = ["pigeons", "white pigeons"]
for kw in keywords:
   response().download(kw, 300)
```

### 3. 