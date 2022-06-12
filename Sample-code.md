# Sample Codes
Sample codes that used in the project
## Setting Thresholds

### Predict test data with trained model
```` python
prediction = model.predict(x_test_40)

#Calculate mean squared error
mse = np.mean(np.power(x_test_40 - prediction, 2), axis=1)
````
### Set thresholds by each sensors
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
