This is a quick guide to running your own Google Sheets API post and get commands. 

1) Download the repository locally

2) Open /src/main/groovy/Runner.groovy

3) Edit the following values:
- `Application_Name` //explain
- `Data_Store_Dir`  //explain
- `spreadsheetId`  //explain
- `data` //explain
- `postRange`  //explain
- `getRange`  //explain

4) Create your own client_secret.json and save it into /src/main/resources
        - Directions currently located within /src/main/resources

5) Build with `gradle build`

6) Run with `gradle -q run`

Explain the finer points of Runner.groovy...