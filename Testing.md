## Test Plan

### Test Tools

- Jest
- Postman
- Manual tests

### Test Strategy

Testing will be performed both automatically and manually. The automated tests focus on unit testing where possible, while manual tests will focus on testing the user interface and integration between different components.

Automated tests can be executed by running the command `npm test` in the terminal. This will run all tests written with Jest. Postman tests can be run automatically using `npm run test:newman`, but they are not run in the CI/CD pipeline since that would require the application to be running, which would require a staging server. Currently, the project only has a deploy server.

The code is automatically linted with ESLint and Prettier by running `npm run lint` in the terminal.

Manual tests will be performed by following the test cases below. If a step in the test case cannot be performed or if the result does not match the expected result, the test case has failed.

If a test case ID is written under `Input`, that test case should be performed first before performing the current test case.

Automated tests should be performed before each implemented feature is merged to develop. Manual tests should be performed before each release of the application. When manual tests are performed, they should be documented in a test report in the wiki together with the results from the automated tests.

GitLab / GitHub pipelines should be used to automatically run unit tests and linting on every commit.

## Test Suites

### TS-1.1 Game Start Test

#### TC-1.1.1 - Start the Game

**Input** - The player is on the start page

**Output** - The game starts.

**Steps**:
1. Click on a game.
2. Click the button to start the game.

### TS-1.2 Game Round Test

#### TC-1.2.1 - Timer Starts

**Input** - TC-1.1.1.

**Output** - The timer starts counting down.

**Steps**: -

#### TC-1.2.2 - Time Runs Out (No Marker)

**Input** - TC-1.1.1.

**Output** - The round ends and a message says that time has run out and the player gets 0 points.

**Steps**:
1. Wait for the time to reach 0.

#### TC-1.2.3 - Time Runs Out (Marker Placed)

**Input** - TC-1.1.1.

**Output** - The round ends and a message says that time has run out and the player gets a score calculated according to the marker's position.

**Steps**:
1. Place a marker on the map.
2. Wait for the time to reach 0.

#### TC-1.2.4 - Timer Resets

**Input** - TC-1.1.1.

**Output** - Compare the results from step 4 and step 1, if the results are the same the test is approved.

**Steps**:
1. Note the number of seconds left on the timer immediately after start.
2. Play a round.
3. Start the next round.
4. Note the number of seconds left on the timer immediately after start.

#### TC-1.2.5 - Correct Answer Marker

**Input** - TC-1.1.1

**Output** - A marker for the correct answer is visible on the map.

**Steps**:
1. Start a game.
2. Click somewhere on the map.
3. Click the "Submit guess" button or equivalent.
4. Ensure that both your guess marker and a marker for the correct answer appear on the map.

### TS-1.3 Total Score Test

#### TC-1.3.1 - Total Score

**Input** - TC-1.1.1

**Output** - The total score is displayed on the screen.

**Steps**:
1. Play a round of the game.
2. Note the score.
3. Proceed to the next round.
4. Repeat steps 1-3 until the game round ends.
5. Sum the scores for all rounds.

### TS-1.4 Upload a Map

#### TC-1.4.1

**Input** - Log in with username `test` and password `12345` and go to the start page.

**Output** - The uploaded image is displayed on the screen as an interactive map.

**Steps**:
1. Click "Upload" or equivalent button at the top of the page.
2. Enter a title.
3. Click "Create game" or equivalent button.
4. Use the file picker in the form to select an image file.
5. Click "Save changes" or equivalent button.
6. Click "Edit locations" or equivalent button.

### TS-1.5 Upload an Image and Link to a Location on the Map

#### TC-1.5.1

**Input** - TC-1.4.1

**Output** - The uploaded image is added to the map.

**Steps**:
1. Use the file picker in the form to select an image file.
2. Click "Pick location" or equivalent button.
3. Place a marker on the map.
4. Click "Confirm" or equivalent button.
5. Click "Add" or equivalent button.
6. Ensure that a marker appears on the map.
7. Click the marker that appears on the map and ensure that the selected image is displayed.
8. Reload the page and ensure that the marker is still there.

### TS-1.6 Login

#### TC-1.6.1 - Create Account

**Input** - Go to the start page and log out if already logged in.

**Output** - Redirected to the start page and see a message indicating that an account has been created.

**Steps**:
1. Click "Sign up" or equivalent button at the top right.
2. Enter a username.
3. Enter a password 5–1000 characters long.
4. Click the button to create an account.
5. If an error message appears saying the username is already taken, go to step 2 and enter another username that is not taken.

#### TC-1.6.2 - Log In

**Input** - Go to the start page and log out if already logged in.

**Output** - Redirected to the start page and see a message indicating that the user has logged in.

**Steps**:
1. Click "Log in" or equivalent button at the top right.
2. Enter the username `test`.
3. Enter the password `12345`.
4. Click the button to log in.

#### TC-1.6.3 - Log In with Wrong Password

**Input** - Go to the start page and log out if already logged in.

**Output** - See a message indicating that the username or password is incorrect.

**Steps**:
1. Click "Log in" or equivalent button at the top right.
2. Enter the username `test`.
3. Enter the password `wrong`.
4. Click the button to log in.

### TS-1.7 Show All Maps

#### TC-1.7.1 - Games Displayed

**Input** - Go to the start page.

**Output** - A number of selectable games are visible.

#### TC-1.7.2 - Links to Each Game

**Input** - Go to the start page.

**Output** - The player is taken to the game page.

**Steps**:
1. Click the start button for the first selectable game.

#### TC-1.7.3 - Game Information Displayed

**Input** - Go to the start page.

**Output** - Each game has a representative image, a title, and the creator's name.

### TS-1.8 Rate Game

#### TC-1.8.1 - Rate Game

**Input** - Log in with username `test` and password `12345`.

**Output** - A vote is registered.

**Steps**:
1. Log in with username `test` and password `12345`.
2. Go to the start page.
3. Click on a game.
4. Play through the game until the leaderboard page is displayed.
5. Click one of the five stars under the text "Rate this game:"
6. Click another star to change your rating.
7. Ensure you have not received an error message.
8. Reload the page.
9. Play through the game again until the leaderboard page is displayed.
10. Ensure you see the same rating you gave earlier.

### TS-1.9 Games Sorted by Rating

#### TC-1.9.1 - Games Sorted by Rating

**Input** - Go to the start page.

**Output** - The games are sorted by rating.

**Steps**:
1. Go to the start page.
2. Ensure that the games are sorted by rating with the highest rating first.

### TS-1.10 View Maps I Have Created

#### TC-1.10.1 - Games Displayed

**Input** - Log in with username `test` and password `12345`.

**Output** - All games created by the user `test` are displayed.

**Steps**:
1. Log in with username `test` and password `12345`.
2. Click "My Games" or equivalent button at the top of the page.
3. A number of games should be displayed.
4. Ensure that it says `by test` under the title of each game.

### TS-1.11 Access Control

#### TC-1.11.1 - Access Denied

**Input** - Log in with username `test` and password `12345`.

**Output** - The user sees the message `message: "Forbidden"` or similar.

**Steps**:
1. Go to https://cscloud7-231.lnu.se/geocreator/game/6825fc7357e587bebb822c17/edit

#### TC-1.11.2 - Access Granted

**Input** - Log in with username `test` and password `12345`.

**Output** - The user sees a form to change the title, description, and map.

**Steps**:
1. Go to https://cscloud7-231.lnu.se/geocreator/game/6825ffe857e587bebb822db6/edit
2. See if you have access to the page.

### TS-1.12 Leaderboard Test

#### TC-1.12.1 - Leaderboard Displayed
**Input** - Go to the start page.

**Output** - A list of players and their scores is displayed.

**Steps**:
1. Start a game according to TC-1.1.1.
2. Play the game until all rounds are completed.
3. Check that the leaderboard is displayed with players and scores.

### TS-1.13 Image Storage Test

**Input** - Visit the page https://cscloud7-231.lnu.se/geocreator/image/6825fc9757e587bebb822c1e

**Output** - An image of a map is displayed.

**Steps**:
1. Visit the page https://cscloud7-231.lnu.se/geocreator/image/6825fc9757e587bebb822c1e
2. Ensure that an image of a map is displayed.

### TS-1.14 Map Component Test

#### TC-1.14.1 - Zoom In/Out

**Input** - TC-1.1.1

**Output** - The map is zoomed in and out.

**Steps**:
1. Place the mouse pointer on the map.
2. Scroll the mouse wheel up.
3. Scroll the mouse wheel down.

#### TC-1.14.2 - Move the Map

**Input** - TC-1.1.1

**Output** - The map moves in the same direction as the mouse was dragged.

**Steps**:
1. Place the mouse pointer on the map.
2. Hold down the left mouse button.
3. Drag the mouse in a direction.
4. Release the left mouse button.

#### TC-1.14.3 - Place Marker

**Input** - TC-1.1.1

**Output** - A marker is placed on the map at the mouse pointer.

**Steps**:
1. Place the mouse pointer on the map.
2. Left-click on the map.

#### TC-1.14.4 - Move Marker

**Input** - TC-1.14.3

**Output** - The marker moves to the mouse pointer.

**Steps**:
1. Place the mouse pointer on the map.
2. Left-click on the map.

#### TC-1.14.5 - Reset Map

**Input** - TC-1.14.3

**Output** - The map's zoom and position are reset to their original state and the marker is removed, i.e., the map looks as it did when the game started.

**Steps**:
1. Move the map with the mouse pointer.
2. Zoom in on the map with the scroll wheel.
3. Click the button to submit your guess.
4. Click the button to go to the next round.

### TS-1.31 - Delete Game

#### TC-1.31.1 - Delete Game

**Input** - Log in and go to the start page.

**Output** - You are redirected to the start page and see a message stating that the game has been deleted.

**Steps**:
1. Click "Upload" or equivalent button at the top of the page.
2. Enter a title.
3. Click "Create game" or equivalent button.
4. Click "My Games" at the top of the page.
5. Click the game you just created.
6. Click the button to delete the game.
7. Confirm that you want to delete the game.
8. Ensure that the game no longer appears in the list of games.

### TS-1.35 Logging

#### TC-1.35.1 - Logging to Terminal

**Input** - Run the application with the environment variable `LOGGER_COMBINED_LOG_FILE=./logs/combined.log`.

**Output** - Logs are written to the terminal and to the file `./logs/combined.log`.

**Steps**:
1. Clone the project to your computer.
2. Open the terminal and navigate to the project folder.
3. Create a file named `.env` in the project folder and write the following in the file:
```
BASE_URL=/geocreator/
SESSION_NAME=test_session_name
SESSION_SECRET=test_session_secret
LOGGER_COMBINED_LOG_FILE=./logs/combined.log
```
4. Install all dependencies by running the command `npm i`.
5. Run the command `docker compose -f docker-compose.dev.yml up --build -d` to start the application.
6. Run the command `docker compose -f docker-compose.dev.yml logs -f --no-log-prefix geocreator` to view the logs in the terminal.
7. Ensure that you see logs from the application in the terminal. The logs should look something like this:
```
[2025-05-22 17:58:49.005] INFO: Connected to MongoDB
[2025-05-22 17:58:49.012] INFO: Server is listening on port 80
```
8. Open the file `./logs/combined.log` and ensure that the logs are written to the file.
9. Run the command `docker compose -f docker-compose.dev.yml down` to shut down the application.

### TS-2.1 Protection Against XSS Attacks

#### TC-2.1.1 - Description

**Input** - Log in with username `test` and password `12345` and go to the start page.

**Output** - The code is not executed in the browser.

**Steps**:
1. Log in with username `test` and password `12345` and go to the start page.
2. Click the "Upload" or equivalent button at the top of the page.
3. Enter a title.
4. Click the "Create game" or equivalent button.
5. Enter the following in the description `<script>alert("Test failed");</script>`
6. Click the "Save changes" or equivalent button.
7. Click the newly created game on the start page.
8. Ensure that no alert appears.
10. Ensure that the description contains the same text you entered earlier.

#### TC-2.1.2 - Username

**Input** - Create the account if it does not already exist or log in with the username `<script>alert("Test failed");</script>` and password `12345` and go to the start page.

**Output** - The code is not executed in the browser.

**Steps**:
1. Click the "Sign up" or equivalent button at the top of the page.
2. Enter the username `<script>alert("Test failed");</script>`.
3. Enter the password `12345`.
4. Click the "Sign up" or equivalent button.
5. If you get an error message saying the username is already taken, click the "Log in" button and enter the same credentials.
5. Click the "Upload" or equivalent button at the top of the page.
6. Enter a title.
7. Click the "Create game" or equivalent button.
8. Go to the start page.
9. Click the newly created game.
10. Ensure that no alert appears.
11. Ensure that the username contains the same text you entered earlier.

### TS-2.2 Protection Against CSRF Attacks

#### TC-2.2.1 - Edit Page

**Input** - Log in with username `test` and password `12345`.

**Output** - The user sees a message like `message: "Forbidden"`.

**Steps**:
1. Log in with username `test` and password `12345`.
2. Visit https://tinyurl.com/42hmk6eu which will try to redirect you to the page for editing a game owned by the user `test`.
3. Ensure that you see a message like `message: "Forbidden"`.

### TS-2.3 Page Load Time Under 2 Seconds

#### TC-2.3.1 - Load Time

**Input** - Go to the start page.

**Output** - The page loads in under 2 seconds.

**Steps**:
1. Prepare a timer.
2. Start the timer as you navigate to the start page.
3. Stop the timer when the page has finished loading.
4. Ensure that the time is under 2 seconds.

### TS-2.4 Support for Latest Version of Firefox and Chrome

#### TC-2.4.1 - Support for Latest Version of Firefox and Chrome

**Input** - Download the latest version of Firefox and Chrome.

**Output** - The same tests pass or fail in both browsers.

**Steps**:
1. Download the latest version of Firefox and Chrome.
2. Open Firefox.
3. Perform all tests that require a browser.
4. Open Chrome.
5. Perform all tests that require a browser.
6. Ensure that the same tests pass or fail in both browsers.

### TS-2.5 README.md

#### TC-2.5.1 - README.md

**Input** - Go to the project's GitLab page.

**Output** - README.md exists in the root directory.

**Steps**:
1. Go to https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator
2. Ensure that README.md exists in the root directory.
3. Ensure that README.md contains installation and configuration instructions, as well as a link to the wiki.

### TS-2.6 Documentation

#### TC-2.6.1 - Documentation

**Input** - Go to the project's wiki.

**Output** - The documentation is available in the wiki.

**Steps**:
1. Go to https://gitlab.lnu.se/1dv613/student/ij222pv/project/-/wikis/home
2. Ensure that the following pages exist in the wiki: project vision, requirements specification, glossary, project plan, architecture and system design, risk list, sprint backlogs, test specification, and test reports. Testspecifikation
