# Welcome to the Shiny-SRA wiki!
## UI Page Structure 
UI Consists of following pages
### 1. Data Input Panel
   * Input Data 
   * Run Table  (Appears when Run data is selected)
   * Brood Table (Appears when Run data is selected)
   * Time Series (SR by year plot, Run, Esc, Harvest by year: Run data only, Esc by year: Escapement data )

### 2. Escapement Only Panel (Appears when Escapement Only data is selected)
   * Percentile Analysis  
   * Risk Analysis 

### 3.SR Model (Appears when S-R and Run data are selected)
#### Bayes Model 
   * Bayes Model (Select Model Analysis) 
   * SR Plot 
   * Yield Plot 
   * ln(R/S) Plot 
   * SR Dist Plot (Overlay Probability distribution of Biological Reference Points)
   * Kobe Plot (Run Data only: Distribution of S and harvest rate)
   * Summary (Summary Table of SR and reference parameters)
   * Model Code (JAG model code)
   * Model Data (JAG model input data)
#### Model Diagnosis 
   * Residuals: pred vs. ob  Recruit, Residual, lnalpha time series (TVA option only) 
   * Run Size pred vs. ob  Run (SS model)
   * Run Age Comp: pred vs. ob  Run Age comp (SS model)
   * Brood Age Comp: pred vs. ob  Brood Age comp (SS model)
   * MCMC data: Usually empty but used to check data

### 4. Escapement Goal Analysis (Appears when S-R and Run data are selected)
#### Smsy & Smax Goal Analyses 
   * Profile  (Profile Analysis)
   * Optimal  (Illustrate how the optimal plot is created)
   * Yield & Recruit (Show bounds against Yield and Recruit curve)
#### Yield & Recruit Goal Analyses: Set EG based on minimum target Yield or Recruit 
   * Yield Goal Analysis  (Profile Analysis)
   * Recruit Goal Analysis  (Profile Analysis)
   * Optimal  (Illustrate how the optimal plot is created)
#### Custom Escapement Goal Range Analyses: EG range and evaluate expected yield and recruit  
   * Profile Analysis  (Evaluate profile based on set EG range
   * Expected Yield (Expected Yield distribution)
   * Expected Recruit (Expected Recruit distribution)
   * Goal Comparison (List multiple simulation results)

### 5. MSE Analysis (Appears when Run data are selected: Management Strategy Evaluation)
#### Management Strategy Evaluation  
   * Simulation Run: Show simulation time plot and summary statistics 
   * Sim Summary: Simulation Summary 
   * Sim replicate: plot each simulation results 
   * Sim rep Data: list each simulation results: This can be used to examine each simulation data 
   * Model Parameters: list MSE model Parameters control  

### 6. Report Output (Output Report)

### 7. Help:  Help Section 
#### Escapement Goal Introduction 
   * Definition
#### Data Input: Help on Input Data formatting 
##### Run Data 
   * SS Data  
   * Age Data  
   * Missing Data  
##### SR and Escapement Only Data
   * SR and Escapement Only Data 
   * Missing Data  
#### Escapement Only Data Analysis 
##### Percentile and Risk Analysis
   * Escapement Only Data
   * Percentile Analyses 
   * Risk Analyses  
#### SR Model 
##### Running SR Model
   * Running Step
   * Model Setting  
   * Model Choice
##### Model Outputs
##### Model Diagnoses
##### SR Equations
   * SR model
   * Model Prediction  
   * Reference Points
   * State-Space Model Equation
#### Escapement Goal Analysis
##### Smsy-Smax Profile Analysis
##### Yield-Recurit Analysis
##### Custom Escapement Goal Analysis
#### MSE Analysis
##### Mode Description
##### Model Analysis









 
   


 

 








