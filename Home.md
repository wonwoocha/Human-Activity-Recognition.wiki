Welcome to the Human-Activity-Recognition wiki!

# [Selected Topic & Repository]
## - Topic Introduction -             
“Human Activity Recognition”
Human Activity Recognition is the problem of classifying sequences of accelerometer data recorded by specialized harness or smart phones into known well-defined movements.

Classical approaches to the problem involve hand crafting features from the time series data based on fixed-sized windows and training machine learning models, such as ensembles of decision trees. The difficulty is that this feature engineering requires strong expertise in the field.

Recently, deep learning methods such as recurrent neural networks like as LSTMs and variations that make use of one-dimensional convolutional neural networks or CNNs have been shown to provide state-of-the-art results on challenging activity recognition tasks with little or no data feature engineering, instead using feature learning on raw data.

## - Dataset Description -               
[Human Activity Recognition Using Smartphones Data Set, UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/human+activity+recognition+using+smartphones)

The data was collected from 30 subjects aged between 19 and 48 years old performing one of six standard activities while wearing a waist-mounted smartphone that recorded the movement data. Video was recorded of each subject performing the activities and the movement data was labeled manually from these videos.
![image](https://github.com/wonwoocha/Human-Activity-Recognition/assets/105867034/98ed711c-7878-48f2-b47d-9ffccbf29f93)


# [Results on Training/Execution of the Code]
### [LSTM Network model]
1) LSTM network models are a type of recurrent neural network that are able to learn and remember over long sequences of input data. They are intended for use with data that is compromised of long sequences of data, up to 200 to 400 time steps.
2) The model can support multiple parallel sequences of input data, such as each axis of the accelerometer and gyroscope data. The model learns to extract features from sequences of observations and how to map the internal features to different activity types.
3) The benefit of using LSTMs for sequence classification is that they can learn from the raw time series data directly, and in turn do not require domain expertise to manually engineer input features. The model can learn an internal representation of the time series data and ideally achieve comparable performance to models fit on a version of the dataset with engineered features.

### [CNN-LSTM Network model] - Transfer Learning 1
1) The CNN LSTM architecture involves using Convolutional Neural Network (CNN) layers for feature extraction on input data combined with LSTMs to support sequence prediction.
2) CNN LSTMs were developed for visual time series prediction problems and the application of generating textual descriptions from sequences of images (e.g. videos). (Specifically, the problems of ‘Activity Recognition’, ‘Image Description’, ‘Video Description’)
3) The CNN LSTM model will read subsequences of the main sequence in as blocks, extract features from each block, then allow the LSTM to interpret the features extracted from each block.

### [ConvLSTM Network model] - Transfer Learning 2
1) A further extension of the CNN LSTM idea is to perform the convolutions of the CNN (e.g. how the CNN reads the input sequence data) as part of the LSTM. This combination is called a Convolutional LSTM, or ConvLSTM for short, and like the CNN LSTM is also used for spatio-temporal data.
2) Unlike an LSTM that reads the data in directly in order to calculate internal state and state transitions, and unlike the CNN LSTM that is interpreting the output from CNN models, the ConvLSTM is using convolutions directly as part of reading input into the LSTM units themselves.


## [Evaluation / Analysis]                 
Model Average Accuracy is incremented when we used CNN-LSTM (90.54 -> 90.607). And again incremented when we used ConvLSTM (90.607 -> 90.614). From these results, we could know that if we use more complicated and refined model, we can get higher model accuracy from given datasets.

