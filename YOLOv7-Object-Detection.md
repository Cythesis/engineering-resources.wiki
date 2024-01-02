## Training Custom Dataset

### 1. Create a virtual environment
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

In the project folder, create a folder named images and move all the obtained images to the folder.

### 3. Labeling the images

* Install and open the labelImg

```cmd
pip install labelImg
labelImg
```

* Next, on the labelImg interface, click on open dir and navigate to the folder containing the images. 
* Then, click on change save dir, create a folder on the same directory as images called labels. Choose the "labels" folder as the save directory.
* Underneath the "Save" option, if the option is not already set to YOLO, then set it to YOLO.
* Now, click on Create RectBox and draw the bounding box on the object as accurate as possible, then type the label name, hit save or ctrl+s and click next image. 
* Repeat this process until all the images have been annotated. Then close the program.

