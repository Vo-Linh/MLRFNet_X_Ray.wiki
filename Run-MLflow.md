1. Move to the folder store source code:

`cd /home/Hung_Data/HungData/Thuc/DATN/SourceCode_Final`

2. Run MLflow server

`mlflow server --backend-store-uri file:mlruns --no-serve-artifacts`

The command's result will be displayed.

<img width="646" alt="image" src="https://github.com/Vo-Linh/MLRFNet_X_Ray/assets/79654917/6768b5cc-3402-4d77-ae8e-d9aab9f5b241">

3. Copy URL `http://127.0.0.1:5000` to any browser

4. If you don't use it directly on the server, you'll need to use SSH tunneling.

`ssh -f -N acmserver -L 5000:acmserver:5000`

_**Attention**_: If you don't need it anymore, you can cancel the server by using the shortcut Ctrl + C.