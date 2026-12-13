Computer Vision and Object Detection

What I Did

I used Pillow and OpenCV to load, resize, crop, and rotate a room image. Then I used a pretrained YOLOv8n model with Roboflow Inference to detect furniture and display bounding boxes, labels, and confidence scores.

I also tested different confidence thresholds, cropped detected objects, and experimented with rectangular and polygon masks.

Observations

I noticed that changing the confidence threshold affects the number of detected objects. A higher confidence score does not always mean the prediction is correct.

I also faced some accuracy issues with furniture detection, which opened the door for me to learn more about fine-tuning pretrained models.

What I Learned

I learned how to process images, run a pretrained object detection model locally, understand confidence scores, and extract objects using bounding boxes and basic masks.
-
