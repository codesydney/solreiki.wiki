## Objective
The objective  of this page is to quickly on board developers in using Flask for the SolReiki project. You can read more about slack [here](https://flask.palletsprojects.com/en/1.1.x/quickstart/#quickstart).

## MVT (Model-View-Template) Pattern
![Capture](https://user-images.githubusercontent.com/7553347/78958741-58fd6380-7b2c-11ea-808c-5f46479a8b24.JPG)
You can see the separation of concerns among the Model(which deals with data), View(which deals with flow orchestration) and Template (which deals with what the customers sees, you can see your HTML, CSS and JS under template folder. 

## How MVT looks like in our SolReiki project scaffold
![image](https://user-images.githubusercontent.com/7553347/78960787-733a4000-7b32-11ea-82a4-16549e7e27e3.png)
Most of our code will be inside the Template layer (ie. HTML/CSS/JS). In fact, there is not that much in the View layer and not yet in Model layer as well as we do not have any database as yet. Once we have some JS, it should be located under /static/js folder. 

## How to run the app locally
![image](https://user-images.githubusercontent.com/7553347/78961159-e3959100-7b33-11ea-945d-d91ae77958f1.png)
1. Clone the GitHub repository.
2. Check if you have python (v3.7 at least) ```python python --version ```
3. Install Flask  ```python pip install flask ``` 
4. Run the app ```python python app.py ```
5. Open a browser and go to ```python http://127.0.0.1:5000/ ```