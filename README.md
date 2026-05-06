Lifespan Trajectory of White Matter Hypointensity

Table of contents

1. Introduction (#Introduction)
2. Datasets (#Datasets)
2.1. Example dataset for the normative reference estimation (#Dataset-norms)
2.2. Example disease dataset for the normative reference application (#Dataset-diseases)
2.3. Example individual data for the personalized application of normative reference (#Dataset-individual)
2.4. Example new dataset for the site-calibration of normative reference (#Dataset-new)
3. Normative models and DPS models (#Models)
3.1 Normative models by GAMLSS (#GAMLSS)
4. Scripts (#Scripts)
4.1 Required R packages and installation (#Check-and-install-packages.R)
4.2 Normative curve estimate and milestone determination (#Normative-model-fit.R)
4.3 Bootstrap analysis of the estimated normative curves (#Bootstrap-normative-mdoel-fit.R)
4.4 Apply normative model to disease datasets (#Disease-application-normative-model.R)
4.5 Apply normative model to an individual case (#Individual-application-normative-model.R)
4.6 Calibrate normative model by new dataset (#Calibration-normative-model-using-new-dataset.R)
4.7 Statistical analyses of deviation score across diseases (#Stastical-analysis-deviations-across diseases)
5. License(#License)





1. Introduction
The codes on T1-WMHyoV normative reference construction and their downstream clinical applications. The example datasets could be found in file “Datasets”; the normative models (references) could be found in file “Models”; the main scripts could be found in file “Scripts". For other detailed scripts on figure plots and comparison analyses, readers could contact the authors: zhuozhizheng@bjtth.org or liuyaou@bjtth.org. Please note that some source functions (#Source-codes) are from Bethlehem, R.A.I., Seidlitz, J., White, S.R. et al. Brain charts for the human lifespan. Nature 604, 525–533 (2022). https://doi.org/10.1038/s41586-022-04554-y.

&#x20;

&#x20;     This GitHub repository contains the main codes necessary to replicate the related normative references and their clinical applications in brain diseases. This repository does not contain the original datasets. We do not have permission to distribute some of the datasets included in the published study. However, many datasets are available upon request from the 	readers, when the corresponding You Liu liuyaou@bjtth.org received the data request.

2. Datasets
Example datasets for normative curve fitting, application, and calibration have been provided. Please note that these are demonstration datasets only, intended for script testing and validation purposes. They do not represent the original datasets used in our study and should not be utilized for research or clinical applications. Regarding the multicenter datasets for which we currently do not have redistribution rights, researchers interested in obtaining these datasets should contact the study authors directly (Zhizheng Zhuo at zhuozhizheng@bjtth.org or Yaou Liu at liuyaou@bjtth.org) to apply for data sharing permissions.
3. Models
Although we cannot share the all individual-level data (original datasets), we are able to share the outcome of the analysis, namely the normative models/fitted curves.

\#GAMLSS contains the all the global and T1-WMHypoV normative models fitted by GAMLSS.

4. Scripts
We have provided the main scripts for the normative reference development and application. For more scripts on the additional statistical analyses and comparative analyses, please contact the authors: zhuozhizheng@bjtth.org or liuyaou@bjtth.org.
4.1 Required R packages and installation (#Check-and-install-packages)
All the R scripts are based on R version 4.3.2. You can download the R from https://cran.r-project.org/bin/windows/base/old/4.3.2/. For more information on R, please refer to https://www.r-project.org/.

\#Check-and-install-packages.R: This script would automatically check and install the required R packages for the normative model fitting, application and plots. You just need run this script in your R.

4.2 Normative curve estimate, milestone determination, and plot (#Normative-model-fit)
#Normative-model-fit.R: This script is for normative model fitting, peak age estimation and normative curve plot. In addition, 10-folds cross-validation for the deviation score calculation of HCs is also included in this script. Run this script, please update the following file paths

### 

\#set your own directory
datapath='***/Source-codes/' #Change the directory where you save the Source-codes  
clinical\_datapath='***<i>/Dataset-norms/Clinical\_vars.csv' #Change the directory where you save the clinical variables
MR\_datapath='/Dataset-norms//MR\_measures.xlsx' #Change the directory where you save the MR measures  
savepath='</i>\*/' #Create and determine the directory where you would save the results

### 

4.3 Bootstrap analysis of the estimated normative curves
#Bootstrap-normative-mdoel-fit.R: As you have constructed the normative models in 4.2, and now need bootstrap analysis of the fitted normative curves and peak ages (here default 1000 bootstraps). You can use this script.
Run this script, please update the following file paths.

### 

\#set your own directory
datapath='\***/Source-codes/' #Change the directory where you save the Source-codes  
feature\_path0='**/V7\_DK/' #Change the path you have saved your normative models in "Normative-model-fit.R"
savepath=paste0(feature\_path0,'bootstrap/') #Create and determine the directory where you would save the results

### 

4.4 Apply normative model to disease datasets
#Disease-application-normative-model.R: Using this script, you can calculate the deviation scores derived from the normative references constructed in 4.2. Please arrange your disease dataset similar as the Dataset-norms. Note that the new HCs which was not trained in the normative models could be arranged here accompanied with disease data for further statistical analysis.
Run this script, please update the following file paths

### 

\#set your own directory
datapath='***/Source-codes/' #Change the directory where you save the Source-codes  
clinical\_datapath='***<i>/Dataset-diseases/Clinical\_vars.csv' #Change the directory where you save the clinical variables  
MR\_datapath='/Dataset-diseases/MR\_measures.xlsx' #Change the directory where you save the MR measures  
savepath1='/V7\_DK' #Change the path you have saved your normative models in "Normative-model-fit.R"
savepath='</i>\*/Diseases'; #Create and determine the directory where you would save the results

### 

4.5 Apply normative model to an individual case
#Individual-application-normative-model.R: Using this script, you can calculate the individual deviation scores derived from the normative references constructed in 4.2. Please arrange your disease dataset similar as the Dataset-norms. In this setting, additional case1 and case2 should be added before the individual data, as the case 1 and case 2 have different sex and site information, which would avoid the potential error for the factor of sex and site included in the models. For a new individual data, you can just replace the individual data with your new data in the files of “Clinical\_vars.csv” and “MR\_measures.xlsx”.

Run this script, please update the following file paths

### 

\#set your own directory
datapath='***/Source-codes/' #Change the directory where you save the Source-codes  
clinical\_datapath='***<i>/Dataset-individual/Clinical\_vars.csv' #Change the directory where you save the clinical variables  
MR\_datapath='/Dataset-individual/MR\_measures.xlsx' #Change the directory where you save the MR measures  
savepath1='/V7\_DK' #Change the path you have saved your normative models in "Normative-model-fit.R"
savepath='</i>\*/Individual'; #Create and determine the directory where you would save the results

### 

4.6 Calibrate normative model by new dataset
#Calibration-normative-model-using-new-dataset.R: This script could help you calibrate the normative models using your own HC datasets, which were not unseen by the original models. This calibrate model could be used for your own disease data or other applications.
Run this script, please update the following file paths

### 

\#set your own directory
datapath='***/Source-codes/' #Change the directory where you save the Source-codes  
clinical\_datapath='***<i>/Dataset-new/Clinical\_vars.csv' #Change the directory where you save the clinical variables  
MR\_datapath='/Dataset-new/MR\_measures.xlsx' #Change the directory where you save the MR measures  
modelpath<-'/V7\_DK' #Change the path you have saved your normative models in "Normative-model-fit.R"
savepath='</i>\*/newsite'; #Create and determine the directory where you would save the results

### 

4.7 Statistical analyses of deviation score across diseases
#Stastical-analysis-deviations-across diseases: This script could be used for the between groups univariate analyses on the deviation scores. You can adjust the disease variable in the script to match your study.
Run this script, please update the following file paths

### 

\#set your own directory
datapath='***/Source-codes/'#Change the directory where you save the Source-codes
feature\_path0='***<i>/Diseases'; #Change the path you have saved your normative models in "Disease-application-normative-model.R"
savepath='</i>\*/Results/Statistical\_analyses\_of\_deviation\_score\_across\_diseases'; #Create and determine the directory where you would save the results

### 

5.License(#License)
MIT License
Copyright (c) \[2025] \[Version V1.0]
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

