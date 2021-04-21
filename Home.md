Welcome to the pal-tracker wiki!

Curl Commands:

Get all time entries

curl -v https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries

Create a time entry

curl -v -XPOST -H"Content-Type: application/json" https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"

Get a time entry by ID

curl -v https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries/${TIME_ENTRY_ID}

Update a time entry by ID

curl -v -XPUT -H"Content-Type: application/json" https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries/${TIME_ENTRY_ID} -d"{\"projectId\": 88, \"userId\": 99, \"date\": \"2019-01-01\", \"hours\": 8}"

Delete a time entry by ID

curl -v -XDELETE -H"Content-Type: application/json" https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/time-entries/${TIME_ENTRY_ID}

Submit this assignment

Submit the assignment using the cloudNativeDeveloperRest gradle task. It requires you to provide the URL of your review application. For example:

cd ~/workspace/assignment-submission
./gradlew cloudNativeDeveloperRest -PserverUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/

cd ~/workspace/assignment-submission
./gradlew cloudNativeDeveloperDatabaseMigrations -PserverUrl=https://pal-tracker-jitender-singh.apps.evans.pal.pivotal.io/
