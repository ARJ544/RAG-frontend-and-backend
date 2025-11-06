# SETUP.md – RAG (Retrieval-Augmented Generation) Starter Kit [Frontend + Backend]

>> ## For preview of this file click `Ctrl + Shift + v` If on Vs_code/cursor
## **Better Read Tips first ([TIP](#tip))**

## 1️⃣ Prerequisites

Make sure you have the following installed:

- Node.js v20+ and npm

- Python v3.11+

- Virtual environment (Optional But Recommended for Python backend).

- Any IDE installed 

## 2️⃣ Download the Project
- You had done already I think!

### Open the extracted folder (RAG-BoilerPlate) in IDE

> Open IDE

> Click on file > Open folder

> Select RAG-BoilerPlate and Open


## OR

> Take reference from images folder in Guide_to_Use folder

> To Open the folder first go into extracted folder(RAG-BoilerPlate) by double clicking

> Here you will see three folders [ backend, frontend and Guide_to_Use ]

> There now right click and there will be option "Open with Code" click that


## 3️⃣ Backend Setup (FastAPI server)

🔹 Python (FastAPI) Backend

1. Open terminal in the IDE **[Ctrl + j]** in **vs_code/cursor**
    - It should look like `C:\Users\<XYZ>\<ABC>\RAG-BoilerPlate>`

2. Navigate to the **backend folder** by running : `cd backend`

> **Remember to create Virtual Environment in backend folder only as u know why**

> If you **do not want to create virtual env** then jump to **Step - 5**

3. Create a virtual environment (optional but recommended) by running : `python -m venv venv`
    > **A Notification will come from Vs_code/Any Ide related to workspace Venv. Just Click YES**
    > **If you are still finding difficulty in creating venv I suggest to jump to Step-5**

4. Activate the virtual environment by running this in the current terminal:
    - Windows: `venv\Scripts\activate`
    - Mac/Linux: `source venv/bin/activate`
        > Then you will see (venv) written before in the terminal. Like this _(venv) C:\Users\XYZ\ABC\RAG-BoilerPlate\backend>_

5. Install dependencies: `pip install -r requirements.txt`

    > This will take quite time as per your Speed of Internet Connection and Installing process ~10-15 min.

    - Now you can deactivate virtual env **If you wish** by running:
        - Windows: `deactivate`
        - Mac/Linux: `deactivate`
            > Then you will see no (venv) written before in the terminal. Like this _C:\Users\XYZ\ABC\RAG-BoilerPlate\backend>_


6. Then Configure environment variables:
    - Open .env file and just paste your **Gemini Api Key** there.

7. Run backend server by running this command in terminal (backend folder): `uvicorn main:app --reload`
    > backend runs on http://127.0.0.1:8000 but when you follow this link you will see {"detail":"Not Found"}


## 4️⃣ Frontend Setup (Next.js)
1. Leave the current running terminal as backend is running there and then.

2. Open new terminal shortcut = ( Ctrl + Shift + ` ) [ Vs Code ]

    > If u see (venv) then run `deactivate` to deactivate.

3. Navigate to frontend folder by running: `cd frontend`

4. Install dependencies by running: `npm install`
    > This will also take time. After installing u will see node_modules folder in frontend.

5. **Optional:-** Run  `npm-check-updates` to check available updates then to update Run `ncu -u` to upgrade package.json then again run `npm install`

6. Run development server by running: `npm run dev` in the same terminal (frontend)
    > Frontend runs on http://localhost:3000

7. **Try not to add very large-long pdf first time(test and try). First add pdf of 1-2 pages or it's your choice to test and try. Later you can modify main.py file there (little decrease chunk-size, little increase chunk-overlap, increase embedding dimensions to 1536, 3024) for better and accurate answers. If you are changing dimensions make sure to change dimension of both text embed and query embed to equal number (1536, 3024). Also You can/should change the Gemini model to latest model in main.py file. But I used cost efficient.**

**REMEMBER - this can increase usage and exhaust api key very fast which can led to error (if on free Gemini Api key)**

8. If got any error here then try deleting **node_modules** folder from **frontend folder** then again follow from **step 2** of **4️⃣ Frontend Setup (Next.js)**

9. If error still persist Use **ChatGpt**😄

## 5️⃣ Optional: Deploying

**Backend**: Render, Railway, or Vercel (serverless)

**Frontend**: Vercel, Netlify, Render any hosting NextJs platform

Make sure to set .env variables in hosting platform settings.

**NOTE:-** Never to publish .env, node_module, venv folder or any sensitive files on GitHub or On hosting platform better you create a .gitignore file as I created in frontend folder.


# TIP
> You can give this Setup.md to **ChatGPT** for understanding. I think you should do that.

> We should always read and understand what each and every file does. 

> Better files to read are:


```
Backend: main.py
Frontend: src/components/my_ui/FileUploadDialog.tsx
 and
 src/components/my_ui/ChatUi.tsx
```

**Also if you are using frontend and getting some errors there then read running backend server in the terminal to know what's happening**