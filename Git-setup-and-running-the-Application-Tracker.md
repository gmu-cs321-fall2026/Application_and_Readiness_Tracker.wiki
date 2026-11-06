## *** Note that the dashboard is currently under development, so the application runs through a console menu.

Pre-reqs:

* Java 17 or newer installed
* Git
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

# Run Locally

Make sure Java 17 or newer is installed.

From the project root, run:

```bash
mkdir -p out
javac -d out app/applicationtracker/*.java
java -cp out Main
```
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
 java -cp out [file name].java 
```

ex: javac -cp out ChecklistTest.java

# Run with Docker

Build the Docker image:

```bash
docker build -t application-tracker .
```

Run the application:

```bash
docker run -it --rm application-tracker
```
