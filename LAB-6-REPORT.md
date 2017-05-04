Write a spark program for the following Machine Learning Task. Create your own dataset for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.

IMPLEMENTATION:
DATA INPUT:
https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/tree/master/Lab%206/Source/SparkProgramming/FeatureExtraction

The dataset is a video about wild animals. Used SIFT to get detailed accuracy of the objects in the video. Used fuzzy classification to classify the images. The red line around the objects indicates that the given image is being recognized in the video.

Object Detection:
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/SparkProgramming/object_detect_1.png)

![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/SparkProgramming/object_detect_2.png)

Obtained accuracy along with final confusion matrix using both Random Forest and Decision Tree model.

Decision Tree (accuracy and confusion matrix):
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/SparkProgramming/decision_tree.png)

Random Forest (accuracy and confusion matrix):
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/SparkProgramming/random_forest.png)

Sample Code:
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/SparkProgramming/sample_code.png)

**Write an Android application 1)Image classification (fuzzy) and object detection through the Spark API 2)Image classification/object detection using Clarifei API https://www.clarifai.com/api Refer to Tutorial 6 for fuzzy image classification/object detection Refer to Tutorial 5 Spark API tutorial. Refer to Tutorial 3 Clarifei API tutorial.**

1.Created a simple application to display the accuracy from both Random Forest and Decision Tree. Used SimpleHttpServer to host a local server and showed the accuracy in the application.
Application Home Page:
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/AndroidProgramming/1.jpg)

Random Forest & Decision Tree Accuracy:

![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/AndroidProgramming/2.jpg)


2. Created a simple application to annotate images. Used the mainframes from tutorial 3 Video Annotation in Android Application.
Application:
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/AndroidProgramming/img_3.png)
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/AndroidProgramming/img_2.png)
![](https://github.com/SAISRIHARSHAS/Big-Data-Analytics-and-Applications-CS5542/blob/master/Lab%206/Documentation/AndroidProgramming/img_1.png)
