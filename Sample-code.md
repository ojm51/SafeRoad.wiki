# Setting Thresholds at Training model

### 🧮Predict test data with trained model
```` python
prediction = model.predict(x_test_40)

#Calculate mean squared error
mse = np.mean(np.power(x_test_40 - prediction, 2), axis=1)
````

### 📊Set thresholds by each sensors
```` python
thresholds = []
for i in range(6):
    #Slice the mse and reshape to 1st Dimension
    curr_mse = mse[0:, i:i+1]
    curr_mse = curr_mse.reshape(x_test_40.shape[0])

    error_df = pd.DataFrame({'Reconstruction_error':curr_mse,
                        'True_class':y_test_40})
    pre, rec, ths = metrics.precision_recall_curve(error_df['True_class'], 
                                                   error_df['Reconstruction_error'])
    best_cnt = abs(pre-rec)

    #Set best threshold
    ths_fixed = ths[np.argmin(best_cnt)]
    thresholds.append(ths_fixed)
    
    print("Threshold",i+1,": ", ths_fixed)
````
### Result thresholds
![thresholds](https://user-images.githubusercontent.com/76027422/173220689-6463f09a-181d-48a7-bb33-6d2e373928bc.png)


# Navigation Bar of Application

### 🔁Change the screen by navigation bar
```` java
class TabSelected implements NavigationBarView.OnItemSelectedListener {
    @SuppressLint("NonConstantResourceId")
    @Override
    public boolean onNavigationItemSelected(@NonNull MenuItem item) {
        switch ((item.getItemId())){

            // Start/Stop anomaly detection
            case R.id.navigation_detection:{
                if(sensoron == 0){
                    item.setTitle("감지 중지");
                    item.setIcon(R.drawable.normal_black_24);
                    showDialog2();
                }
                else{
                    sensoron = 0;
                    num = 0;
                    item.setTitle("감지 시작");
                    item.setIcon(R.drawable.run_black_24);
                }
                return true;
            }

            // Contact user's guardian
            case R.id.navigation_call:{
                Intent intent = new Intent(Intent.ACTION_CALL, Uri.parse("tel:"+phoneNumber));
                startActivity(intent);
                return true;
            }

            // Register personal information
            case R.id.navigation_info:{
                Intent intent_info = new Intent(MainActivity.this, writeInfo.class);
                startActivity(intent_info);
                return true;
            }
        }
        return false;
    }
}
```` 

# Abnormal behavior detection in application
### ⚖Compare sensor data with thresholds
```` java
//predict the output with the sensor value
try { 
    Interpreter tflite = getTfliteInterpreter("tensorModel_220611.tflite");
    tflite.run(input, output);
}
catch (Exception e){
}

//calculate mean squared error with output
float[] total = new float[]{(float)0.0,(float)0.0,(float)0.0,(float)0.0,(float)0.0,(float)0.0};
for(int i=0; i<40; i++){
    for(int j=0; j<6; j++){
        total[j] += Math.pow((input[0][i][j]-output[0][i][j]), 2);
    }
}

boolean is_anormal = false;

float[] thres = new float[]{(float)8.8811,(float)4.3594,(float)1.8163,(float)2.9902,(float)2.4207,(float)4.574};

float totalval = 0;
float thresval = 0;
for(int i=0; i<6; i++){
    totalval=totalval+total[i]/40;
    thresval=thresval+thres[i];
}

//if the average of the sensor value is higher than the threshold average
//The abnoral becomes true
if(totalval/6 > thresval/6){ //threshold
    is_anormal = true;
}

//If abnormal is true and dialog is not showing, send message.
if (is_anormal) {
    if (!dialog.isShowing()) {
        sensoron=0;
        showDialog();
        sending = 0;
    }
}
```` 

