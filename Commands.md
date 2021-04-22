ubuntu@ip-172-31-85-126:~/workspace/assignment-submission$ history
    1  cf help
    2  mkdir -p ~/workspace/assignment-submission
    3  cd ~/workspace/assignment-submission
    4  gradle wrapper
    5  touch build.gradle
    6  buildscript {
    7  }
    8  apply plugin: "io.pivotal.pal.assignments.plugin"
    9  assignments {
   10  }
   11  ll
   12  cd..
   13  cd.
   14  history
   15  cd/
   16  cd ..
   17  ll
   18  unzip pal-tracker.zip 
   19  git log --graph --decorate --oneline --all
   20  cd ..
   21  git log --graph --decorate --oneline --all
   22  cd workspace/
   23  cd pal-tracker/
   24  git log --graph --decorate --oneline --all
   25  git remote add origin git@github.com:mjitendersingh/pal-tracker.git
   26  git branch
   27  git push origin main --tags
   28  ssh-genkey
   29  ssh-keygen
   30  cd ..
   31  cd .ssh
   32  ls
   33  cat id_rsa.pub
   34  cd ..
   35  cd workspace/
   36  cd pal-tracker/
   37  git push origin main --tags
   38  gradle wrapper --gradle-version 6.6.1 --distribution-type all
   39  history
   40  touch build.gradle
   41  touch settings.gradle
   42  cf help
   43  cf --help
   44  cf --login
   45  cf --login help
   46  cf login --help
   47  cf login -a https://api.sys.evans.pal.pivotal.io -ujsing161-ford -p "pyx5dfwr"
   48  cf push --help
   49  cf push -p --random-route
   50  cf push pal-tracker -p --random-route
   51  cf push pal-tracker -p build/libs/pal-tracker.jar --random-route
   52  cf logs pal-tracker --recent'
cf logs pal-tracker --recent
   53  cf logs pal-tracker --recent
   54  cf push pal-tracker -p build/libs/pal-tracker.jar --random-route --no-start
   55  cf set-env pal-tracker JBP_CONFIG_OPEN_JDK_JRE '{ jre: { version: 11.+ } }'
   56  cf start pal-tracker
   57  cf apps
   58  cf restage pal-tracker
   59  cf apps
   60  cd ~/workspace/assignment-submission
   61  ./gradlew cloudNativeDeveloperSimpleApp -PserverUrl=https://http://pal-tracker-thankful-gorilla-hk.apps.evans.pal.pivotal.io/
   62  ./gradlew cloudNativeDeveloperSimpleApp -PserverUrl=https://pal-tracker-thankful-gorilla-hk.apps.evans.pal.pivotal.io/
   63  ./gradlew cloudNativeDeveloperSimpleApp -PserverUrl=https://http://pal-tracker-thankful-gorilla-hk.apps.evans.pal.pivotal.io/
   64  ./gradlew cloudNativeDeveloperSimpleApp -PserverUrl=https://pal-tracker-optimistic-bonobo-li.apps.evans.pal.pivotal.io
   65  ./gradlew cloudNativeDeveloperSimpleApp -PserverUrl=https://pal-tracker-optimistic-bonobo-li.apps.evans.pal.pivotal.i
   66  ./gradlew ./gradlew cloudNativeDeveloperSimpleApp -PserverUrl=https://pal-tracker-optimistic-bonobo-li.apps.evans.pal.pivotal.io -PserverUrl=https://pal-tracker-optimistic-bonobo-li.apps.evans.pal.pivotal.io
   67  ./gradlew cloudNativeDeveloperCloudFoundry -PserverUrl=https://pal-tracker-optimistic-bonobo-li.apps.evans.pal.pivotal.io
   68  cd ~/workspace/assignment-submission
   69  ./gradlew cloudNativeDeveloperReviewPipeline -PreviewUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/
   70  ./gradlew cloudNativeDeveloperReviewPipeline -PreviewUrl=https://pal-tracker-optimistic-bonobo-li.apps.evans.pal.pivotal.io/
   71  ./gradlew cloudNativeDeveloperReviewPipeline -PreviewUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/
   72  cd ~/workspace/assignment-submission
   73  ./gradlew cloudNativeDeveloperRest -PserverUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/
   74  history
cd ~/workspace/assignment-submission
./gradlew cloudNativeDeveloperDatabaseAccess -PserverUrl=https://https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/

./gradlew cloudNativeDeveloperHealthMonitoring -PserverUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/actuator

docker run -i -t --rm -e DURATION=300 -e NUM_USERS=10 -e REQUESTS_PER_SECOND=5 -e URL=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io  pivotaleducation/loadtest

cd ~/workspace/assignment-submission
./gradlew cloudNativeDeveloperScaling -PserverUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io

---------------------------------------------------------------
ubuntu@ip-172-31-85-126:~/workspace/pal-tracker$ history
    1  cd ..
    2  cd pal-tracker/
    3  jps -l
    4  kill 351087
    5  cf push pal-tracker -p build/libs/pal-tracker.jar --random-route --no-start
    6  cf push pal-tracker -p build/libs/pal-tracker.jar 
    7  cf log
    8  cf logs
    9  cf logs pal-tracker --recent
   10  cf set-env WELCOME_MESSAGE=Howdy from Cloud Foundry 
   11  cf set-env pal-tracker WELCOME_MESSAGE Howdy from Cloud Foundry 
   12  cf set-env pal-tracker 'WELCOME_MESSAGE' 'Howdy from Cloud Foundry' 
   13  cf restart pal-tracker
   14  ./gradlew clean build
   15  cf set-env pal-tracker 'WELCOME_MESSAGE' 'Howdy from Cloud Foundry' 
   16  cf push pal-tracker -p build/libs/pal-tracker.jar 
   17  cf delete pal-tracker
   18  cf push
   19  git lola
   20  git config --global alias.lola "log --graph --decorate --pretty=oneline --abbrev-commit --all"
   21  git lola
   22  ps -ef
   23  cf ps -ef
   24  ll app/
   25  cf ll app/
   26  cf app
   27  cf apps
   28  cf ssh
   29  cf ssh pal-tracker -i 0
   30  cf map route pal-tracker-jitender-singh.apps.evans.pal.pivotal.io
   31  cf map-route pal-tracker-jitender-singh.apps.evans.pal.pivotal.io
   32  cf domains
   33  cf map-route pal-tracker pal-tracker-jitender-singh.apps.evans.pal.pivotal.io
   34  cf map-route pal-tracker-jitender-singh apps.evans.pal.pivotal.io
   35  cf create-route pal-tracker-jitender-singh apps.evans.pal.pivotal.io
   36  cf target
   37  cf create-route
   38  cf create-route sandbox pal-tracker-jitender-singh.apps.evans.pal.pivotal.io
   39  cf create-route sandbox pal-tracker-jitender-singh apps.evans.pal.pivotal.io
   40  cf create-route sandbox apps.evans.pal.pivotal.io
   41  cf create-route sandbox apps.evans.pal.pivotal.io pal-tracker-jitender-singh
   42  cf check-route
   43  cf check-route pal-tracker-jitender-singh apps.evans.pal.pivotal.io
   44  cf create-route sandbox pal-tracker-jitender-singh.apps.evans.pal.pivotal.io
   45  cf create-route sandbox apps.evans.pal.pivotal.io pal-tracker-jitender-singh.apps.evans.pal.pivotal.io
   46  cf map-route pal-tracker-jitender-singh apps.evans.pal.pivotal.io
   47  cf map-route pal-tracker pal-tracker-jitender-singh apps.evans.pal.pivotal.io
   48  cf map-route pal-tracker apps.evans.pal.pivotal.io --hostname pal-tracker-jitender-singh
   49  curl -v localhost:8080/time-entries
   50  curl -v -XPOST -H"Content-Type: application/json" localhost:8080/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
   51  curl -v localhost:8080/time-entries/${TIME_ENTRY_ID}
52  curl -v localhost:8080/time-entries
   53  curl -v -XPOST -H"Content-Type: application/json2 localhost:8080/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
curl -v localhost:8080/time-entries

curl -v localhost:8080/time-entries



   54  curl -v localhost:8080/time-entries
   55  curl -v -XPOST -H"Content-Type: application/json" localhost:8080/time-entries -d"{\"projectId\": 2, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
   56  curl -v localhost:8080/time-entries
   57  curl -v localhost:8080/time-entries/2
   58  curl -v localhost:8080/time-entries/${TIME_ENTRY_ID}
   59  curl -v -XPUT -H"Content-Type: application/json" localhost:8080/time-entries/${TIME_ENTRY_ID} -d"{\"projectId\": 88, \"userId\": 99, \"date\": \"2019-01-01\", \"hours\": 8}"
   60  curl -v -XDELETE -H"Content-Type: application/json" localhost:8080/time-entries/2
   61  curl -v localhost:8080/time-entries
   62  curl -v -XPOST -H"Content-Type: application/json" https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
   63  curl -v -XDELETE -H"Content-Type: application/json" https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries/1
   64  history
ubuntu@ip-172-31-85-126:~/workspace/pal-tracker$ 
65  cf create-service p.mysql db-small tracker-database
   66  cf services
   67  cf bind-service --help
   68  cf markeetplace
   69  cf marketplace
   70  cf services
   71  cf service tracker-database
   72  mysql -uroot < databases/tracker/create_databases.sql
   73  flyway -url="jdbc:mysql://localhost:3306/tracker_dev" -locations=filesystem:databases/tracker clean migrate
   74  flyway -url="jdbc:mysql://localhost:3306/tracker_test" -locations=filesystem:databases/tracker clean migrate
   75  mysql -u tracker
   76  show tables;
   77  show tables
   78  show table
   79  mysql -u tracker
   80  mysql -uroot < databases/tracker/create_databases.sql
   81  flyway -url="jdbc:mysql://localhost:3306/tracker_dev" -locations=filesystem:databases/tracker clean migrate
   82  flyway -url="jdbc:mysql://localhost:3306/tracker_test" -locations=filesystem:databases/tracker clean migrate
   83  mysql -u tracker
   84  mysql -uroot < databases/tracker/create_databases.sql
   85  flyway -url="jdbc:mysql://localhost:3306/tracker_dev" -locations=filesystem:databases/tracker clean migrate
   86  flyway -url="jdbc:mysql://localhost:3306/tracker_test" -locations=filesystem:databases/tracker clean migrate
   87  mysql -u tracker
   88  cf bind-service ==help
   89  cf service
   90  cf services
   91  cf bid-service pal-tracker tracker-database
   92  cf bind-service pal-tracker tracker-database
   93  cf env pal-tracker
   94  history




