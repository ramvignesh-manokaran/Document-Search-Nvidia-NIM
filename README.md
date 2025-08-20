### Document search using Nvidia-NIM

## Setting Up environment

1.Run below command to create python environment
 ```bash
conda create -p venv python==3.10 -y  
```

2. Create requirements.txt file with required libraries.

3. Activate environment by running below command.
 ```bash
conda activate venv/ 
```
4. Install all libs in requirements.txt using below command.
```bash
pip install -r requirements.txt
```

5. Please create an nvidia. account and create a api key to invoke model.

## Executing the project

1.Run 'app.py' file using below command from respective folder.
 ```bash
python run app.py 
```

2.Run 'finalapp.py' file using below command from respective folder.
 ```bash
streamlit run finalapp.py 
```