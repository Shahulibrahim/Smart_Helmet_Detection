PROJECT IMPLEMENTATION 

Before we start coding, let’s ensure Python (3.6 or later) is installed on your 
computer. You can check your Python version by typing python -
version or python3 --version in your terminal. If you don’t have Python, you 
can download it for free from https://www.python.org/downloads/. 

Download the ‘requirements.txt‘ file containing all the dependencies above. 

Simply run the following command. It will automate the whole task in one 
go.

pip install -r requirements.txt

Training of YOLO Model on Custom Dataset 

Download the bike helmet detection dataset from roboflow.com. 
Now unzip the downloaded dataset.

Training YOLOv8 Model with Custom Dataset using Colab 

Open Google Colab, sign in with your Gmail account, and open a new 
notebook. 
Now go to the ‘Runtime‘ menu, select ‘Change runtime type‘, choose ‘T4 
GPU‘ for the Hardware accelerator, and save it. 

Let’s check whether the GPU is running perfectly or not using the following 
command: 

!nvidia-smi 
!pip install ultralytics 

Now open your Google Drive and navigate to ‘My Drive.’ Now, create a 
folder named ‘Datasets’ under ‘My Drive’ and inside the ‘Datasets’ folder, 
create one more folder ‘BikeHelmet.’ 

 
Now open the ‘data.yaml‘ file in the text editor and modify the path variable 
to: “../drive/MyDrive/Datasets/BikeHelmet.”   

Insert the following command in a new cell and run it: 

from google.colab import drive 
drive.mount('/content/drive') 

Now we will start training our YOLO model with our helmet detection 
dataset. Again, create a new cell, insert the command below, and run it. 

!yolo task=detect mode=train model=yolov8l.pt 
data=../content/drive/MyDrive/Datasets/BikeHelmet/data.yaml epochs=100 
imgsz=640 

After the completion of the training, go to the ‘Files’ section in your Colab 
dashboard and navigate through these folders: ‘runs’ -> ‘detect’ -> ‘train’ -> 
‘weights’. Inside the ‘weights’ folder, you will see ‘best.pt’ and ‘last.pt,’ 
these two files. Download ‘best.pt‘ from there. 

Setting Up the Environment 
Create a separate folder named “Hetmet_Detector” for this project. Under 
this folder, create two more folders named ‘Weights‘ and ‘Media‘ to store 
pre-trained YOLO models and images, respectively. 

Place the Downloaded YOLO Model 
In the previous section, we trained our YOLO model with a custom helmet 
detection dataset and downloaded a file named ‘best.pt.’ Now, place this file 
inside the ‘Weights’ folder. 
