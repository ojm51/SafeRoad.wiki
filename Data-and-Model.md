# Dataset
### 📱Data collecting method
* Use smart phone built-in sensors (Accelerometer/Gyroscope)
* Assuming that the smartphone is naturally placed in the pocket
* Position the screen toward the body at the upside-down state
* Read the Sensor value every 0.05 seconds

![sensors](https://user-images.githubusercontent.com/76027422/173226733-6da5fc5e-588c-4b7a-98d5-7d5ab4e44b66.png)

### 📊Collected Data
Data size: 200000, Data features: 6

![image](https://user-images.githubusercontent.com/76027422/173227108-05c8b8e7-2575-44c3-9e78-36b16cca07c5.png)

### 🔍Data filtering/Normalization
* Filtering: Kalman filter -> eliminate the noise data
* Sampling: Window size 40 lines(about 2.5 seconds)
* Normalization: z-score normalization

![image](https://user-images.githubusercontent.com/76027422/173227856-97f83358-35c1-46ae-b6ef-b60c7894f948.png)

# Model
## Features
### 1. Anomaly Detection
* Using classification -> frequency of abnormal behavior is very low and there are too many situations
* Using normal data, find abnormal patterns
### 2. Unsupervised Learning
* As we said before, the anomaly data is very hard to collect and there are too many different situations.
* We can use unsupervised learning - only use normal data
### 3. LSTM Auto Encoder
* LSTM: Good for learning time sequence data
* Auto Encoder: Learn patterns of normal data

![image](https://user-images.githubusercontent.com/76027422/173228473-73ab4bef-e583-41cf-9c0b-56fbabecc284.png)
