# 1. Functional Requirements (Optional)

**[1.1](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/1) As a player, I want to be able to start a game session**

A player should be able to start a game session by selecting a map on the start page. Each selection should display a representative image of the map, a title, and the creator's name.

Manual tests: TS-1.1

**[1.2](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/2) As a player, I want to be able to play a game session**

### Use Case

#### Main Scenario

1. The selected map and a random location image are displayed to the user.
2. A timer starts and counts down from 30 seconds or a time specified by the game creator.
3. The user clicks on the map to mark a location.
4. A marker appears at the selected location.
5. If the user wishes, they can move the marker to another location in the same way as step 3, as many times as they want.
6. The user can click a button to submit their guess.
7. A marker is shown with the correct answer, and a score based on the distance to the answer marker is displayed on the screen.
8. The user can click a button to proceed to the next question.
9. Steps 1-8 are repeated until the user has played a specified number of rounds.
10. The player's total score is compiled and displayed on the screen.
11. A leaderboard is shown with the top players' names and their scores.
12. The user is given the option to play again.

#### Alternative Scenarios

3a. Time runs out and the player receives 0 points for the round. Show a marker for the correct answer on the map and continue from step 8.

6a. Time runs out and the score is calculated based on the last position of the marker.

10a. If the user is registered, their result is added to the leaderboard before it is displayed.

10b. If the user is not registered, a button to register is shown.

### Sub-requirements

- 1.13
- 1.14

Manual tests: TS-1.2

**[1.3](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/3) As a player, I want to see my total score for a game session after playing**

The total score is calculated by summing the scores for all rounds. The score for each individual round is given by `⌊1000*min(e^(-10x)*1.1,1)+0.5⌋` where x is the distance between the guess and the correct answer. The distance `x=1` is the same as the average of the map's width and height.

Manual tests: TS-1.3

**[1.4](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/4) As a game creator, I want to be able to upload my own map**

A game creator should be able to click a button on the start page to go to a view where they can upload an image in at least png or jpeg format. In the same view, they should be able to enter a title and click a button to create the map.

Manual tests: TS-1.4

**[1.5](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/5) As a game creator, I want to be able to upload my own images and link them to locations on a map**

When a game creator creates a map, they should be able to upload images that are linked to locations on the map. The creator should be able to upload images in at least png or jpeg format. The creator should also be able to specify a location on the map where the image should be placed during upload. The creator should be able to delete previously placed images.

Manual tests: TS-1.5

**[1.6](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/6) As a user, I want to be able to register and log in**

A user should be able to register by providing a username, email address, and password. The user should also be able to log in with their username or email address and password. The password must be 5–1000 characters long.

Manual tests: TS-1.6

**[1.7](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/7) As a player, I want to be able to view a list of all games**

Players should easily be able to view all games on the start page. The maps should be displayed in a list with a representative image, a title, and the creator's name. The player should be able to click a game to start a session.

Manual tests: TS-1.7

**[1.8](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/8) As a player, I want to be able to rate games**

Players should be able to give a rating between 1-5 stars for a game after playing a session. Each player should only be able to give one rating per game, and the player should be able to change their rating.

Manual tests: TS-1.8

**[1.9](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/9) As a player, I want to see games sorted by ratings on the start page**

The average rating for each game is displayed with the map on the start page. The games should be sorted by rating, with the highest rating shown first.

Manual tests: TS-1.9

**[1.10](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/10) As a game creator, I want to be able to see a view of the maps I have created**

From the start page, the creator should be able to click a button to go to a view where they can see all the maps they have created. In this view, the creator should be able to see a representative image of the map.

Manual tests: TS-1.10

**[1.11](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/11) As a user, I should not be able to edit maps created by others**

Manual tests: TS-1.11

**[1.12](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/12) As a player, I want to see a leaderboard for each map**

Manual tests: TS-1.12

**[1.13](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/13) The database should be able to store and serve images to clients**

Manual tests: TS-1.13

**[1.14](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/14) The map in a game session should be implemented with leaflet**

When a player clicks on the map, a marker should be placed at the clicked location. The marker should be movable by clicking a new location on the map.

The map should be zoomable with the mouse scroll wheel. The player should be able to move the map with the mouse pointer (not the map container).

The map should be implemented with leaflet.

Manual tests: TS-1.14

**[1.31](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator/-/issues/31) As a game creator, I want to be able to delete a game**

Manual tests: TS-1.31

**1.35 The application should be able to log error messages and other information to the terminal and files for easier troubleshooting**

Manual tests: TS-1.35

## 2. Non-functional Product Requirements

**2.1 Protection against XSS attacks**

Manual tests: TS-2.1

**2.2 Protection against CSRF attacks**

Manual tests: TS-2.2

**2.3 Page load time under 2 seconds**

Manual tests: TS-2.3

**2.4 Support for the latest version of Firefox and Chrome**

Manual tests: TS-2.4

**2.5 README.md**

README.md must exist in the project's root directory on GitLab and must contain installation and configuration instructions for the project and a link to the wiki.

Manual tests: TS-2.5

**2.6 The project must be documented**

The wiki must contain documentation according to the requirements of the course for which the project is created. This includes project vision, requirements specification, glossary, project plan, architecture and system design, risk list, sprint backlogs, test specification, and test reports.

Manual tests: TS-2.6

## 3. Organizational Requirements

### 3.1 Version Control

**3.1.1 Version control must be done using git**

**3.1.2 GitLab must be used to store the code and manage issues**

**3.1.3 Git branches must be used when implementing features**

#### Workflow:

1. A branch is created for a new feature.

  `git checkout -b feature-name`

2. Code is written and committed to the branch.

  `git add .`

  `git commit -m "description of changes"`

3. When the code is ready and tested, it is merged into the main branch.

  `git checkout main`

  `git merge feature-name`

4. If merge conflicts occur, they are resolved.

5. When everything is ready and tested, the changes are pushed to GitLab.

  `git push origin main`

**3.1.4 Git tags must be used to mark code releases**

#### Workflow:

1. A tag is created for the new version.

  `git tag -a v1.0 -m "version 1.0"`

2. The tag is pushed to GitLab.

  `git push origin v1.0`

### 3.2 Code Standard

**3.2.1 Code must be formatted using prettier and eslint for a consistent code standard.**

**3.2.2 Code must use ECMAScript modules (ESM) for importing and exporting modules.**

**3.2.3 Code must be divided into modules to separate different parts of the application.**

**3.2.4 Code must be written in TypeScript instead of JavaScript, except for libraries and code files copied from previous projects.**

### 3.3 Code Documentation

**3.3.1 All non-anonymous methods and classes must be documented using JSDoc, which can be used to generate external documentation for the application.**

**3.3.2 Code must be well-documented with comments to facilitate understanding.**

### 3.4 Testing

Testing must be performed according to the [test specification](../Testning/Testspecifikation.md).

## 4. External Requirements

### 4.1 Ethical Requirements

**4.1.1 User-generated content**

Since the site contains user-generated content, users must be informed that the content they upload must not be offensive in any way. The site must also inform users that they may only upload images they have permission to use.

**4.1.2 Copyright**

The project primarily targets users who want to upload screenshots from computer games. Since screenshots from games are copyrighted by the game companies, it is unclear whether game companies allow the use of screenshots from their games. However, game companies rarely have an interest in enforcing copyright for screenshots, as screenshots can lead to greater exposure for their games.

**4.1.3 Administration**

The site must have contact information for the administrator so that users can contact them if they believe any user-generated content is offensive or violates copyright. The administrator must also be able to remove content either through a custom-built interface or by directly deleting data from the database.

### 4.2 Laws & Standards

The application will handle user data in the form of usernames, passwords, and other user-generated content. These will be stored in a database, and passwords will be hashed using argon2. The user will be informed of this via the privacy policy and will be given the opportunity to delete or change their data by contacting the administrator via email. The user will also be informed that they have the right to request their data in accordance with GDPR.
