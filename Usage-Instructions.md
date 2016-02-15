# Running the Squall Locally*
1. From the command line clone the repository 
<br />`git clone https://github.com/ikinsella/squall.git`
2. Change directory to flaskapp
<br />`cd squall/flaskapp/`
3. Make the python virtual environment 
<br />`make env`
4. Activate the virtual environment 
<br />`source env/bin/activate`
5. Create database and server
<br />`python manage.py createdb`
<br />`python manage.py server`
6. Open Chrome and navigate to localhost (http://127.0.0.1:5000/)
<br /><br />* You must use a Unix based OS
# Setting Up a Batch in Squall