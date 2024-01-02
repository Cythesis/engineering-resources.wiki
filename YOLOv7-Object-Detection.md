## Training Custom Dataset

### 1. Create a virtual environment

Create a project directory and create a virtual conda environment. And create folders for training. In your **anaconda prompt**:

```cmd
conda create -n yolov7-custom python=3.9
```
```cmd
conda activate yolov7-custom
mkdir E:\Work\Python\Tello\yolov7-custom
E:
cd E:\Work\Python\Tello\yolov7-custom
mkdir train && mkdir train\images && mkdir train\labels && mkdir val && mkdir val\images && mkdir val\labels
```

### 2. Download and setup YOLOv7

*  Download YOLOv7 [here](https://codeload.github.com/WongKinYiu/yolov7/zip/refs/heads/main).
*  Extract YOLOv7 to the project folder and rename it to yolov7-custom.
*  * Install all dependencies of the yolov7 package. In your Anaconda terminal, navigate to the yolov7-custom folder and run:

```cmd
curl -L -o yolov7-custom.zip https://codeload.github.com/WongKinYiu/yolov7/zip/refs/heads/main
tar -xf yolov7-custom.zip -C .
ren yolov7-main yolov7-custom
del yolov7-custom.zip
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip3 install -r requirement.txt
```

### 3. Obtain images

Download your images from your source of choice, alternatively, scrape the image of the web. To scrape the images first install simple image download:

```cmd
pip3 install simple_image_download==0.4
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

### 4. Labeling the images

* Install and open the labelImg

```cmd
pip install labelImg
labelImg
```

* Next, on the labelImg interface, click on open dir and navigate to the folder containing the images. 
* Then, click on change save dir, and choose the "labels" folder as the save directory.
* Underneath the "Save" option, if the option is not already set to YOLO, then set it to YOLO.
* Now, click on Create RectBox and draw the bounding box on the object as accurate as possible, then type the label name, hit save or ctrl+s and click next image. 
* Repeat this process until all the images have been annotated. Then close the program.





