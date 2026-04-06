## **Project Overview**

Customer demand forecasting is a critical challenge in the retail industry, especially for large-scale chains like Walmart. Accurate sales prediction helps businesses optimize inventory, manage supply chains efficiently, and make better staffing and financial decisions.

In this project, we focus on predicting weekly sales for different departments across 45 Walmart stores using historical sales and markdown data. The dataset includes various features such as store type, department, holiday indicators, promotional markdowns, and macroeconomic factors like CPI, unemployment rate, and fuel prices. The goal is to build reliable forecasting models that can capture trends, seasonality, and external influences on sales.

Throughout the project, we perform detailed exploratory data analysis (EDA) to understand data patterns, handle missing and inconsistent values, and merge multiple datasets to create a unified view. We also engineer meaningful features, particularly around time (week/date) and promotions, to improve model performance.

We apply a combination of statistical and machine learning techniques, including time series models like ARIMA and regression-based models such as Random Forest, to forecast sales. Special attention is given to handling sparse data, tuning model parameters, and comparing different models using multiple evaluation metrics.

The project emphasizes not only prediction accuracy but also practical applicability, ensuring that the results can be used for real-world retail decision-making such as inventory planning, demand forecasting, and business strategy optimization

### Steps for running the notebook locally

The Python 3.10 version is supported for the execution of this project.
1. Running the codes locally: Python 3.10
    - Create a virtual environment: In the terminal or command prompt, use the following command to create a new virtual environment:

        - For Windows:
            `py -3.10 -m venv env`

        - For macOS and Linux:
            `python3 -m venv venv`
        This command creates a new virtual environment named "venv" in the current directory.

    - Activate the virtual environment:

        - For Windows (Command Prompt):
            `venv\Scripts\activate`


        - For macOS and Linux (Terminal) :
            `source venv/bin/activate`
    
Once the virtual environment is activated, you should see the environment name (e.g., (venv)) in the terminal or command prompt.

- Install project requirements: With the virtual environment active, you can now install the required packages for your project. Typically, the required packages are listed in a requirements.txt file. Make sure you have the requirements.txt file for your project.

2. Setup the pip and installing dependencies in Virtual environment

    - Upgrade pip
        `python -m pip install --upgrade pip`

    - To install the requirements, use the following command:
        `pip install -r requirements.txt`
        
## **Execution Instructions**

* Install the requirements using the command 'pip install -r requirements.txt'
* When running the Jupyter Notebook, make sure to select the kernel corresponding to the virtual environment you created. This ensures that the notebook runs within that environment.
