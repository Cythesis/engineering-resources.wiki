## Training Custom Dataset

### 0. Prerequisites

* Anaconda


### 1. Create a virtual environment

Create a project directory and create a virtual conda environment. And create folders for training. In your **anaconda prompt**:

```cmd
conda create -n yolov7-custom python=3.9
```
```cmd
conda activate yolov7-custom
mkdir E:\Work\Python
E:
cd E:\Work\Python
```


### 2. Download and setup YOLOv7

Download the YOLO installation and unpack it in the project directory, then install its dependencies:

```cmd
curl -L -o yolov7-custom.zip https://codeload.github.com/WongKinYiu/yolov7/zip/refs/heads/main
tar -xf yolov7-custom.zip -C .
ren yolov7-main yolov7-custom
del yolov7-custom.zip
pip3 install -r .\yolov7-custom\requirements.txt
pip3 install FuzzyTM>=0.4.0
pip3 install blosc2~=2.0.0
pip3 install cython>=0.29.21
pip3 install sentencepiece
cd .\yolov7-custom
mkdir data\train && mkdir data\train\images && mkdir data\train\labels && mkdir data\val && mkdir data\val\images && mkdir data\val\labels
copy data\coco.yaml data\custom_data.yaml
notepad data\custom_data.yaml
```

In custom_data.yaml, replace it with this:

```
# train and val data as 1) directory: path/images/, 2) file: path/images.txt, or 3) list: [path1/images/, path2/images/]
train: ./data/train 
val: ./data/val

# number of classes
nc: 1

# class names
names: [ 'put_your_class_here' ]
```

Next download the weights, standard weights can be used, alternatively tiny version can be used for weaker GPUs.

Standard (in notepad, change number of classes (nc) from 80 to 1):
```cmd
copy cfg\training\yolov7.yaml cfg\training\yolov7-custom.yaml
notepad cfg\training\yolov7-custom.yaml
curl -L -o weight.pt https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7.pt
```

Tiny (in notepad, change number of classes (nc) from 80 to 1):
```cmd
copy cfg\training\yolov7-tiny.yaml cfg\training\yolov7-custom.yaml
notepad cfg\training\yolov7-custom.yaml
curl -L -o weight.pt https://github.com/WongKinYiu/yolov7/releases/download/v0.1/yolov7-tiny.pt
```


### 3. Obtain images

Download your images from your source of choice, alternatively, scrape the image of the web. To scrape the images first install simple image download:

```cmd
pip3 install simple_image_download==0.4
echo keywords = ["pigeons", "white pigeons"] > download_images.py && ^
echo images = 300 >> download_images.py && ^
echo from simple_image_download import simple_image_download as simp  >> download_images.py && ^
echo response = simp.simple_image_download  >> download_images.py && ^
echo for kw in keywords:  >> download_images.py && ^
echo     response().download(kw, images) >> download_images.py && ^
notepad download_images.py
```

Modify the keywords and images to download then run the file:

```cmd
python download_images.py
```

Finally, **move the all the images** to ./train/images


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
* Cut ~15% of the images and labels and place them in their respective folder in val.

### 5. Training model

```cmd
python train.py --workers 1 --device 0 --batch-size 8 --epochs 100 --img 640 640 --data data/custom_data.yaml --hyp data/hyp.scratch.custom.yaml --cfg cfg/training/yolov7-custom.yaml --name yolov7-custom --weights weight.pt
```

To retrain the model, ensure to delete labels.cache from data\train and data\val before repeating step 4.

### 6. Testing model

```cmd
copy .\runs\train\yolov7_custom\weights\best.pt .\yolov7_custom.pt
```

To test, copy a random image from validation and paste it to the main folder and rename it 1.jpg for ease of use. Then run:

```cmd
python detect.py --weights yolov7_custom.pt --conf 0.5 --img-size 640 --source 1.jpg --view-img --no-trace
start .\runs\detect\exp\1.jpg
```


