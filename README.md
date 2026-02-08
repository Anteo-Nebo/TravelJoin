TravelJoin Setup Guide

Follow these steps to get the TravelJoin project running on your computer.

Prerequisites

Before starting, make sure you have:

Visual Studio Code (VS Code) or a similar IDE.

MySQL Workbench (with MySQL Server and Shell installed).

Python 3.11 (or any version between 3.8 and 3.11 — required for Pillow library).
Important: During Python installation, check “Add Python to PATH”.

Step 1: Open the Project

Place the project folder somewhere on your computer.

Open the folder in VS Code (or a similar IDE).

Open a new terminal inside VS Code (the default terminal is PowerShell).

Step 2: Create a Virtual Environment

Navigate to the project folder:

cd TravelJoin


Create a virtual environment:

python -m venv venv

Step 3: Activate the Virtual Environment

 On Windows, PowerShell may block virtual environments by default. Fix it with:

Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned


Now, activate the environment:

.\venv\Scripts\Activate


You should see (venv) in your terminal prompt.

Step 4: Install Project Dependencies

Move to the folder containing requirements.txt (if different):

cd ..


Install dependencies:

python -m pip install -r requirements.txt


Wait for it to finish. Warnings are usually okay.

Step 5: Setup MySQL Database

Open settings.py in the project and update the DATABASES section with your MySQL credentials.

You can also change the database name (default: traveljoin).

Open MySQL Workbench and create a database with the same name you set in settings.py:

CREATE DATABASE traveljoin;

Step 6: Migrate Database Models

Go back to the project folder (where manage.py is located):

cd TravelJoin


Create migrations:

python manage.py makemigrations


Apply migrations:

python manage.py migrate


After this, your database will have all the necessary tables.

Step 7: Run the Server

Start the server:

python manage.py runserver


Open the provided link in your browser (Ctrl + Click in VS Code).

You can now register, login, and share posts in the project.

To stop the server, press Ctrl + C in the terminal.

That’s it! You’re ready to use TravelJoin.
