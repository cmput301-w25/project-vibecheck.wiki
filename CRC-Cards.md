# CRC Cards

## Login/Signup

### LoginActivity

| Responsibilities                                                   | Collaborators    |
| ------------------------------------------------------------------ | ---------------- |
| `Have text fields to enter username and password`                  | `Profile`        |
| `Check if username and password pair match a pair in the database` | `SignUpActivity` |
| `Have sign-up link`                                                |                  |
| `Contains login button`                                            |                  |
| `Getting profile data from the database`                           |                  |

### SignUpActivity

| Responsibilities                                                            | Collaborators   |
| --------------------------------------------------------------------------- | --------------- |
| `Have text fields to enter username and password and password confirmation` | `Profile`       |
| `Create profile`                                                            | `LoginActivity` |
| `Add created profile to database`                                           |                 |
| `Contains "Sign up" button`                                                 |                 |

## Mood Event

### Emoticon

| Responsibilities        | Collaborators             |
| ----------------------- | ------------------------- |
| `Stores emoticon image` | `Mood`                    |
|                         | `MapActivity`             |
|                         | `MoodHistory`             |
|                         | `MoodHistoryActivity`     |
|                         | `MoodHistoryEntry`        |
|                         | `MoodHistoryEntryAdapter` |

### Mood

| Responsibilities                                                                                                                                                              | Collaborators          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| `Tracking mood events and their associated information (emotional state, social situation, date and time, description (optional), location (optional) and image (optional)).` | `MoodHistory`          |
| `Emotional state are from a preset selection of states`                                                                                                                       | `Emoticon`             |
| `Social situation must be from a preset selection of situations(alone, with one other person, with two to several people, or with a crowd)`                                   |                        |
| `Enforce size of photo to be less than 65536 bytes`                                                                                                                           | `AddMoodEventActivity` |
|                                                                                                                                                                               | `PhotoUtils`           |

### AddMoodEventActivity

| Responsibilities                                                          | Collaborators |
| ------------------------------------------------------------------------- | ------------- |
| `Contains drop-down bar to select a mood`                                 | `Mood`        |
| `Uses emoticons and colours to aid in representing a mood`                | `MoodUtils`   |
|                                                                           | `Emoticon`    |
| `Contains text field to enter mood description`                           | `MoodHistory` |
| `Contains field to optionally select social situation`                    | `Mood`        |
| `Contains button to add a photo`                                          | `PhotoUtils`  |
| `Allow user to cancel or confirm photo by pressing corresponding buttons` | `PhotoUtils`  |
| `Contains button to control whether the mood is private or public`        |               |
| `Creates a mood event`                                                    |               |
| `Adds mood event to user's MoodHistory`                                   | `MoodHistory` |

### PhotoUtils

| Responsibilities               | Collaborators |
| ------------------------------ | ------------- |
| `Allow user to upload a photo` | `Mood`        |

### Comment

| Responsibilities                                                                                                                 | Collaborators |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| `Stores comment ID, mood event ID, user ID and username of commenter, comment text and the date and time the comment was posted` | `Mood`        |

### CommentAdapter

| Responsibilities                                | Collaborators             |
| ----------------------------------------------- | ------------------------- |
| `Stores comments for a mood event`              |                           |
| `Allows comments to be retrieved and displayed` | `MyMoodDisplayFragment`   |
|                                                 | `UserMoodDisplayFragment` |

### MyMoodDisplayFragment

| Responsibilities                          | Collaborators    |
| ----------------------------------------- | ---------------- |
| `Display the logged-in user's mood event` | `Mood`           |
|                                           | `MoodUtils`      |
| `Display comments and likes`              | `Comment`        |
|                                           | `CommentAdapter` |

### UserMoodDisplayFragment

| Responsibilities              | Collaborators    |
| ----------------------------- | ---------------- |
| `Display a user's mood event` | `Mood`           |
|                               | `MoodUtils`      |
| `Display comments and likes`  | `Comment`        |
|                               | `CommentAdapter` |

## Mood History

### MoodHistory

| Responsibilities                                               | Collaborators        |
| -------------------------------------------------------------- | -------------------- |
| `Keeps track of mood events that are visible (given a filter)` | `MoodHistoryEntry`   |
|                                                                | `MoodFilterFragment` |

### MoodFilterFragment

| Responsibilities                                                                               | Collaborators |
| ---------------------------------------------------------------------------------------------- | ------------- |
| `Applies filters to the mood history and displays the mood events that match the given filter` | `MoodHistory` |

### MoodHistoryEntry

| Responsibilities                                                                                                             | Collaborators |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------- |
| `Represents entries in the mood history; contains the mood event and a boolean value indicating whether the event is public` | `Mood`        |

### MoodHistoryEntryAdapter

| Responsibilities                | Collaborators      |
| ------------------------------- | ------------------ |
| `Displays mood history entries` | `Mood`             |
|                                 | `MoodHistoryEntry` |

### MoodHistoryActivity

| Responsibilities                                                                | Collaborators             |
| ------------------------------------------------------------------------------- | ------------------------- |
| `Displays the mood history and applies the selected filter to the mood history` | `MoodHistory`             |
|                                                                                 | `MoodFilterFragment`      |
|                                                                                 | `MoodHistoryEntry`        |
|                                                                                 | `MoodHistoryEntryAdapter` |
| `Allows mood events to be sorted by reverse chronological order`                | `MoodHistory`             |

## Home

### HomeActivity

| Responsibilities                                                                                                                          | Collaborators |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| `Lists the most recent mood events of the participants a user follows`                                                                    | `Profile`     |
| `Displaying additional information of a mood on demand`                                                                                   |               |
| `Contains filter button`                                                                                                                  |               |
| `List of mood events are filterable by recency(happened this week), emotional state and the “reason why” text containing a certain word.` |               |

### HomeFragment

| Responsibilities                                                     | Collaborators           |
| -------------------------------------------------------------------- | ----------------------- |
| `Displays the home page and controls navigation to other activities` | `HomeScreenViewModel`   |
| `Displays the logged-in user's mood events`                          | `HomeScreenPostAdapter` |
|                                                                      | `Mood`                  |
|                                                                      | `MoodUtils`             |
| `Allows the logged-in user to search for mood events`                | `MoodHistory`           |

### HomeScreenPostAdapter

| Responsibilities                                                  | Collaborators  |
| ----------------------------------------------------------------- | -------------- |
| `Displays mood events`                                            | `HomeFragment` |
|                                                                   | `HomeActivity` |
| `Allows the logged-in user to click on a mood event to expand it` | `Mood`         |
| `Allows the user to filter the mood events by a query`            | `Mood`         |

### HomeScreenViewModel

| Responsibilities                                                               | Collaborators |
| ------------------------------------------------------------------------------ | ------------- |
| `Gets the mood events from the database and updates the home screen as needed` | `Mood`        |

## Mood Map

### MapActivity

| Responsibilities                                                                                          | Collaborators |
| --------------------------------------------------------------------------------------------------------- | ------------- |
| `Stores map with pinned locations of mood events of the user or followed participants.`                   | `MoodHistory` |
| `Pins correspond to the filters on the mood history of the user or mood history of followed participants` |               |
| `Allow the user to see the most recent mood events of participants within 5km of their current location`  |               |

## Profile

### ProfileActivity

| Responsibilities                                                                                                                                                                                                                                                                             | Collaborators |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| `Displays the logged-in user's profile info, including: display name and username, follower and following counts, personal information, preference settings (for notifications, for whether their profile should be public), and a list of follow requests that can be accepted or declined` |               |
| `Allows personal information and settings to be updated (ensuring that the display name is unique)`                                                                                                                                                                                          |               |
| `Allows follow requests to be accepted or denied, and then updates the follower request list`                                                                                                                                                                                                |               |

### PublicProfileActivity

| Responsibilities                                                                          | Collaborators     |
| ----------------------------------------------------------------------------------------- | ----------------- |
| `Display profile photo, display name, follower count and following count of another user` |                   |
| `Display following status Send Request(Unfollowed)/Pending/Following`                     | `ProfileActivity` |
| `Send Request view must be clickable and when clicked must send follow request to user`   | `ProfileActivity` |
| `Shows mood history of participant if they are followed, an image of a lock otherwise`    |                   |
| `Allow user to log out at the press of a button`                                          | `LoginActivity`   |

## Search For Users

### SearchUserResult

| Responsibilities                                                                        | Collaborators             |
| --------------------------------------------------------------------------------------- | ------------------------- |
| `Stores information about a retrieved user, including username and number of followers` | `SearchUserResultAdapter` |

### SearchUserResultAdapter

| Responsibilities          | Collaborators      |
| ------------------------- | ------------------ |
| `Displays search results` | `SearchUserResult` |
|                           | `SearchActivity`   |

### SearchActivity

| Responsibilities                                             | Collaborators             |
| ------------------------------------------------------------ | ------------------------- |
| `Searches for and retrieves a given user if the user exists` | `SearchUserResult`        |
|                                                              | `SearchUserResultAdapter` |
| `Displays the results of the query`                          | `SearchUserResult`        |
|                                                              | `SearchUserResultAdapter` |
