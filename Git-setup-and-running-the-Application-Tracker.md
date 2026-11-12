## *** This application can be run via a console menu or by running using Live Server through VScode.

Pre-reqs:

* Java 17 or newer installed
* Git
* Live Server (if going to run the web app)
* Docker (optional)

# Git setup

clone the repo (skip if this has been done already)
```
git clone <URL from git>
```
```
cd Application_and_Readiness_Tracker
```

### ** Make sure main is the most up to date version: **

```
git checkout main
```
```
git pull origin main
```

# Run Locally via console menu

Make sure Java 17 or newer is installed.

From the project root, run:

```bash
mkdir -p out
javac -d out app/applicationtracker/*.java
java -cp out Main
```

# Run via Live Server

Navigate to an html file; either application tracker, dashboard, checklist, or calendar.

```
app/main/resources/static/[feature]/ file.html
```
ex. 

```
app/main/resources/static/calendar/calendar_view.html
```

Right click anywhere in the file and search for "Open With Live Server" and click it. This will redirect you to a web page showing the Application and Readiness Tracker.

## Running Tests

### 1. compile 

```
javac -d out app/applicationtracker/*.java 
javac -d out tests/*.java
```

(can optionally put both paths from above on one line after javac -d out)
i.e:

```
javac -d out app/applicationtracker/*.java tests/*.java
```
### 2. Run

```
 java -cp out [file name]
```

ex: java -cp out ChecklistTest

# Run with Docker

Build the Docker image:

```bash
docker build -t application-tracker .
```

Run the application:

```bash
docker run -it --rm application-tracker
```
