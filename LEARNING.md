## Step 1: Data exploration (4 Dec 2026)

What I built:
A Kaggle notebook (notebooks/01-data-exploration.ipynb) that loads the BDD100K 2018 training labels, turns them into two pandas tables (one row per image, one row per bounding box) and draws the labelled boxes on any image with Pillow.

What I found (numbers):
- 69,863 labelled training images and 1,286,871 boxes, about 18 boxes per image.
- Time of day: 52.6% daytime, 40.0% night, 7.2% dawn/dusk. Night is common in this dataset, so it is not a rare case.
- Weather: 53.5% clear, 7.3% rainy, 7.9% snowy, 0.2% foggy (about 140 images), 11.6% undefined.
- Classes are very imbalanced: 713,211 car boxes against 136 train boxes, a ratio of about 5,200 to 1. Car, traffic sign and traffic light make up about 90% of all boxes.
- 55% of all boxes are small (area under 32 x 32 pixels, the COCO definition). For traffic lights it is 88%, for traffic signs 75%.
- Night images have 16.4 boxes on average, daytime images 19.9.

Problems I hit and how I fixed them:
- FileNotFoundError when opening images. The labels only store the file name, and this Kaggle copy keeps the train images in subfolders (trainA, trainB, testA, testB), which look like a CycleGAN day/night layout. I fixed it by searching the train folder once and building a dictionary from file name to full path.
- I checked labels against files: all 69,863 labelled images exist on disk. 137 images on disk have no label, so I do not use them.
- This copy has the 2018 labels, where some class names differ from the 2020 release (person, bike, motor instead of pedestrian, bicycle, motorcycle).

Hypotheses to test later:
- Training at a higher input resolution will raise accuracy on traffic lights and signs more than any other change, because most of them are small.
- The model will score lowest on rare classes (train, motor, rider) and on foggy images, but these scores will be unreliable because there are so few examples.
- Some of the gap in boxes per image at night comes from objects the annotators missed in the dark. If so, the model will be penalised at night for correct detections that have no label.

What I learned:
- A bounding box is stored as two corners, (x1, y1) top-left and (x2, y2) bottom-right, in pixels, with y counting down from the top of the image.
- Width, height and area follow from the corners, and COCO groups boxes into small (under 1,024 pixels), medium (up to 9,216) and large.
- Labels and image files are stored separately and linked only by file name, so I check that they match before using a dataset.
- Looking at the class and size distributions before training tells me where the model is likely to fail.