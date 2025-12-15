# Module: 1

### 1.1: Introduction

- MLOps
    - Best practices for putting ML in the production
    - It helps -
        - Experimenting
        - Retraining easily with just one click
        - Deploying model
        - Monitoring model
- Example in the course
    - Predicting the duration of the taxi trip
- Best practices
    - 3 steps
        - Design
        - Train
        - Operate

### 1.2: Environment Preparation

- Create codespace for the environment
- Install Github Codespaces plugin in local vscode
- Connect codespace from the local vscode
- Install Conda

### 1.3: Training Ride Duration Prediction Model

- Reading parquet files
    - pip install pyarrow
    - pd.read_parquet(”<file_name>”)
- Extract duration from dropoff-time and pickup-time
    - df[”duration”] = df.dropoff - df.pickup
- Convert timedelta to minutes
    - df.duration.apply(lambd td: td.duration.total_seconds() / 60)
- Check the distribution of target variable
    - sns.displot(df.duration)
    - df.duration.describe([percentiles=[0.95, 0.98, 0.99])
- Filter out the trips by the duration
    - df = df[(df.duration ≥ 1) & (df.duration ≤ 60)]
- Select categorical variables
    - Pickup location ID
    - Dropoff location ID
- Select numerical variables
    - Trip distance
- Convert the categorical vars to string to do one-hot encoding because they are int
    - df[cat] = df[cat].astype(str)
- Convert to dictionary
    - df[cat + num].to_dict(orient=”records”)
- Get the feature matrix
    - X_train = dv.fit_transform(dict_train)
- Get the target y
    - y_train = df.duration.values
- Train the model with Linear Regression
    - lr = LinearRegression()
    - lr.fit(X_train, y_train)
- Get the prediction
    - y_pred = lr.predict(X_train)
- Compare y_pred & y_train
    - sns.displot(y_pred)
    - sns.displot(y_train)
- Get RMSE score
    - mean_squared_error(y_train, y_pred, squared=False)
- Refactor
    - Create preprocessing function
    - Create train & validation feature matrix
    - Train the model
    - Get RMSE on validation X
- Train the model with Lasso Regression
    - Lasso
        - Linear Regression with Regularization
    - lr = Lasso(alpha=0.001)
    - lr.fit(X_train, y_train)
- Train the model with Ridge Regression
    - lr = Ridge()
    - lr.fit(X_train, y_train)
- Concatenate the pickup and dropoff location for train and val
    - df[”PU_DO”] = df[”pickup”] + “_” + df[”dropoff”]
- Include only the PU_DO in the categorical variables
    - cat = [”PU_DO”]
- Test again with Linear Regression, Lasso, and Ridge
- Save the LinReg model with pickle

### 1.4: Course Overview

- Notebooks are intended for the experiments
- Model training process
    - Train multiple models and it requires to save their scores
- Experiment tracking & model management
    - Log the scores with experiment tracker
    - Save the model into the model registry
    - MLflow will be used for these
- ML pipelines
    - Load & prepare data ⇒ Vectorize ⇒ Train
    - Prefect & Kubeflow will be used for these
- Model deployment
    - Serve the model as web-service
- Model monitoring
    - If there is performance drop, the monitoring system will alert to engineers or retrain automatically
- Best practices
    - Automation with DevOps practices
- Processes
    - Collaboration and working together

### 1.5: MLOps Maturity Model

- How the ML operations is getting mature
- There are 5 Levels in the maturity model
- Level 0: No MLOps
    - No automation
    - All code in Jupyter notebook
- Level 1: DevOps, No MLOps
    - Releases are automated
    - Unit & integration tests
    - CI/CD
    - Ops metrics
    - No experiment tracking
    - No reproducibility
    - Data scientist separated from engineers
- Level 2: Automated Training
    - Training pipeline
    - Experiment tracking
    - Model registry
    - Low friction deployment
    - Data scientist works with engineers
- Level 3: Automated Deployment
    - Easy to deploy model
        - Data prep ⇒ Train model ⇒ Deploy model to a ML platform
    - A/B test on ML platform to do model comparison
    - Model monitoring
- Level 4: Full MLOps Automation
    - Deploy model ⇒ Monitor model → If performance drop ⇒ Retrain automatically
- When to be at each level
    - POC ⇒ Level 0
    - Out of POC to Production ⇒ Level 1
    - More ML cases ⇒ Level 2, 3, 4
        - Most models enough with Level 2
        - When monitoring is required, move to Level 3
        - Level 4 is not necessary