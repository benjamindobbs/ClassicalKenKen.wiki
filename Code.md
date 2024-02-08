# How does the Code Work
Refer to documentation from forked repo for specifics. 

## Home Page
Script loads pertinent information, see submitscore.js for more information
```
</style>
<script src="submitscore.js"></script>
</head>
```
Define the two button for sign in / sign out
```
    <button id="authorize_button" onclick="handleAuthClick()">Sign In</button>
    <button id="signout_button" onclick="handleSignoutClick()">Sign Out</button>  
```

Load google APIs and google client
```
    <script async defer src="https://apis.google.com/js/api.js" onload="gapiLoaded()"></script>
    <script async defer src="https://accounts.google.com/gsi/client" onload="gisLoaded()"></script>
```

Create the buttons and other elements. Buttons must be created after gapi and gis are loaded
```
    <button id="create_button" onclick="startGame()">New Game</button>
    <button id="clear_button" onclick="hide()">Reset</button>
    <hr>
    Time: <span id="time" class="timer"></span>s
    <div id="container"></div>
    <div id="info">
        <h3 id="playerData"></h3>
        <h5 id="submitMessage"></h5></div>
    <script src="kenken.js"></script>
```

## submitscore.js
Create client id and api key
```
const CLIENT_ID = '*********************';
const API_KEY = '***********************';
```

Define docs needed for APIs
```
const DISCOVERY_DOCS = ["https://sheets.googleapis.com/$discovery/rest?version=v4","https://gmail.googleapis.com/$discovery/rest?version=v1"];
```

Define used scopes
```
const SCOPES = 'https://www.googleapis.com/auth/spreadsheets https://www.googleapis.com/auth/gmail.readonly https://www.googleapis.com/auth/userinfo.email';
```
Google SSO Handling
```
/**
 * Callback after the API client is loaded. Loads the
 * discovery doc to initialize the API.
 */
async function initializeGapiClient() {
    await gapi.client.init({
        apiKey: API_KEY,
        discoveryDocs: DISCOVERY_DOCS,
    });
    gapiInited = true;
    maybeEnableButtons();


}

/**
 * Callback after Google Identity Services are loaded.
 */
function gisLoaded() {
    tokenClient = google.accounts.oauth2.initTokenClient({
        client_id: CLIENT_ID,
        scope: SCOPES,
        callback: '', // defined later
    });
    gisInited = true;
    maybeEnableButtons();

    // generateBoard();
    // setInterval(updateTime, 1000);
}

/**
 * Enables user interaction after all libraries are loaded.
 */
function maybeEnableButtons() {
    if (gapiInited && gisInited) {
        document.getElementById('authorize_button').style.visibility = 'visible';

    }
}

/**
 *  Sign in the user upon button click.
 */
function handleAuthClick() {
    tokenClient.callback = async (resp) => {
        if (resp.error !== undefined) {
            throw (resp);
        }
        document.getElementById('signout_button').style.visibility = 'visible';
        document.getElementById('authorize_button').innerText = 'Refresh';
        document.getElementById('create_button').style.visibility = 'visible';
        document.getElementById('clear_button').style.visibility = 'visible';
        // var profile = auth2.currentUser.get().getBasicProfile();
        // console.log(profile.getName());
        // console.log(profile.getEmail());
    };

    if (gapi.client.getToken() === null) {
        // Prompt the user to select a Google Account and ask for consent to share their data
        // when establishing a new session.
        tokenClient.requestAccessToken({ prompt: 'consent' });
    } else {
        // Skip display of account chooser and consent dialog for an existing session.
        tokenClient.requestAccessToken({ prompt: '' });
    }


}

/**
 *  Sign out the user upon button click.
 */
function handleSignoutClick() {
    const token = gapi.client.getToken();
    if (token !== null) {
        google.accounts.oauth2.revoke(token.access_token);
        gapi.client.setToken('');
        document.getElementById('content').innerText = '';
        document.getElementById('authorize_button').innerText = 'Authorize';
        document.getElementById('signout_button').style.visibility = 'hidden';
    }
```
Gets email associated to google ID 
```
async function getIdentity(){
    response = await gapi.client.gmail.users.getProfile({
    "userId": "me"
  });
      return response.result.emailAddress;
}
```
API call to write score to database and notify user it was successful
```
async function writeScore(score) {
  let identity = await getIdentity();
  let response;
  var resource = {
  "majorDimension": "ROWS",
  "values": [[Date.now(),identity,score]]
  }
  try {
      // Fetch first 10 files
      response = await gapi.client.sheets.spreadsheets.values.append({
          "spreadsheetId": "*******************************",
          "range": "A1",
          "insertDataOption": "INSERT_ROWS",
          "responseValueRenderOption": "UNFORMATTED_VALUE",
          "valueInputOption": "RAW",
          "resource": resource
      });
      console.log(response);
      document.getElementById('submitMessage').innerHTML=("Successfully Submitted Score");
  } catch (err) {
      console.log(err.message);
      document.getElementById('submitMessage').innerHTML=("Error Submitting Score. Have Instructor Check Console Log");
      return;
  }
}
```
Find rank for current user
```
async function getRank() {
    rankResponse = await gapi.client.sheets.spreadsheets.values.get({
      spreadsheetId: '**********************',
      range: 'Ranks!A2:C',
    });
    var identity = await getIdentity();
    // console.log('Response',rankResponse.result);
    var emailColumn = rankResponse.result.values.map(function(value,index){return value[0]});
    var userRow = emailColumn.indexOf(identity);
    if (userRow >-1){
      var rankColumn = rankResponse.result.values.map(function(value,index){return value[2]});
      var userRank = rankColumn[userRow];
    }else{
      userRank=1;
    }

    // console.log('Idendity',identity);
    // console.log('All Emails', emailColumn);
    // console.log('User Row Index',userRow);
    // console.log('All Ranks', rankColumn);
    // console.log('Expected Rank',userRank);
   return userRank;
}
```

## KenKen.js
I did not write the majority of this code, refer to forked repo for information about that. This section will just cover what I tweaked/added

New variables to use
```
var spentTime = 0;
var gameOver = false;
var hintsGiven = false;
var hintLocations =[];
var guesses = 0;
var score = 0;
var rank;
```
Finds random places on the board to give hints. The number is determined by the difficulty. This gets called after the board is generated. This function also makes sure there are no duplicate hint locations. 
```
function giveHints(numHints){
  hintLocations=[];
  if(hintsGiven==false){
    for(var i=0;i<numHints;i++){
      var iy = Math.floor(Math.random()*size);
      var ix = Math.floor(Math.random()*size);
      if(!checkRepeat([iy,ix])){
        hintLocations.push([iy,ix]);
        var valueDiv = document.getElementById('r' + iy + 'c' + ix);
        valueDiv.innerHTML = board[ix + iy * size];
        valueDiv.style.display = 'block';
      }else{
        i--;
      }
    }
    hintsGiven=true;
    function checkRepeat(arr) {
      return hintLocations.some(subArray =>
        subArray.length === arr.length && subArray.every((value, index) => value === arr[index])
      );
    }
  }
}
```

This uses the returned rank value and rounds to the whole number. Rank + 2 = board size, if the rank exceeds 7 the grid is set to 9.
```
 function setBoardDifficulty(difficultyRating){
    //determines board sized based on difficulty
    // console.log('Difficulty @ Set Difficulty',difficultyRating);
    if(Math.floor(difficultyRating)<7){
    size = Math.floor(difficultyRating)+2;
    }else{
        size=9;
    }
  }
```

Set hint difficulty finds the decimal after the rank and set the number of hints the player receives scaling from 1/3 of all cells to 1/7 of all cells 
```
function setHintDifficulty(difficultyRating){
    //determines the number of hints based on difficulty
    var partialRank = difficultyRating - Math.floor(difficultyRating);
    // console.log('Partial Rank Set to',partialRank);
    if(difficultyRating<7){
        if(partialRank<.1){
            return Math.floor(size*size/3);
          }
          else if(partialRank<.3){
            return Math.floor(size*size/4);
          }
          else if(partialRank<.5){
            return Math.floor(size*size/5);
          }
          else if(partialRank<.8){
              return Math.floor(size*size/6);
            }
          else if(partialRank>.8){
          return Math.floor(size*size/7);
          }
    }else{
        return 0;
    }

  }
```