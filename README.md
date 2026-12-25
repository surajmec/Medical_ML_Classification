# Medical_ML_Classification


Switching Between Machine Learning Models
The current implementation uses the Random Forest (RF) classifier by default. To experiment with other classification models, replace the model names in Line 40 and Line 56 with the corresponding model names listed below.
Model                                    	Exact Python class name
Random Forest                            	RandomForestClassifier
Multilayer Perceptron (MLP)	              MLPClassifier
Support Vector Machine (SVM)	            SVC
Extreme Gradient Boosting (XGBoost)	      XGBClassifier
1D Convolutional Neural Network (1D-CNN)	CNN1D
Code modifications:
Line 40: candidate_model = RandomForestClassifier
Line 56: final_model = RandomForestClassifier
We have also uploaded a html file of the notebook that contains all the outputs.
