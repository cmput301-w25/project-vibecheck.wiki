## Login/Signup
### LoginActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Have text fields to enter username and password` | `Profile` |
| `Check if username and password pair match a pair in the database` | `SignupActivity` |
| `Have sign-up link` |  |
| `Contains login button` |  |
| `Getting profile data from the database` |  |

### SignupActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Have text fields to enter username and password and password confirmation` | `Profile` |
| `Create profile` | `LoginActivity` |
| `Add created profile to database` |  |
| `Contains "Sign up" button` |  |

## Mood Event 
### MoodEvent
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Tracking mood events and their associated information(date and time, emotional state, trigger(optional), emotional state(optional), reason(photo and/or textual), location(optional) and social situation).` | `MoodHistory` |
| `Emotional state should be from a preset selection of states` | `FollowerManager` |
| `Social situation must be from a preset selection of situations(alone, with one other person, with two to several people, or with a crowd)`| `Emoticon` |
| `Enforce size of photo to be less than 65536 bytes` | `LogYourMoodActivity` |
|  | `AddPhotoActivity` |

### LogYourMoodActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Contains drop-down bar to select mood` | `MoodEvent` |
| `Contains text field to enter mood description` | `MoodHistory` |
| `Contains field to optionally select social situation`| `MoodDropdownActivity`  |
| `Contains field to optionally enter a Trigger`| `SocialSituationSelectionActivity` |
| `Contains button to add a photo`| `AddPhotoActivity` |
| `Creates a mood event`|  |
| `Adds mood event to user's MoodHistory`|  |

### MoodDropdownActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `List radio buttons for each emotion and associated emoticon` | `LogYourMoodActivity` |
| `Allow the user to select how they are feeling` | `Emoticon` |

### SocialSituationSelectionActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `List radio buttons for each social situation` | `LogYourMoodActivity` |
| `Allow the user to select the social situation` |  |

### AddPhotoActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Allow user to upload a photo` | `MoodEvent` |
| `Allow user to add a Location` |  |
| `Allow user to cancel or confirm photo by pressing corresponding buttons` |  |


## Mood History
### MoodHistory
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores user’s mood events or the most recent mood events of the participants a user follows` | `MoodEvent` |
| `Sorts list of mood events by date and time in reverse chronological order`| `FollowerManager` |
| | `Profile` |
| | `MoodMap` |
| | `DashboardActivity` |
| | `LogYourMoodActivity` |

### DashboardActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Lists the most recent mood events of the participants a user follows` | `Profile` |
| `Displaying additional information of a mood on demand` |  |
| `Contains filter button`|  |
| `List of mood events should be filterable by recency(happened this week), emotional state and the “reason why” text containing a certain word.`|  |

### PersonalMoodHistoryActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Display the mood history of the user` | `Profile` |
| `Displaying additional information of a mood on demand` |   |
| `Facilitating the editing and deletion of mood events.`|  |
| `Contains filter button and text field for location filtering`|  |
| `List of mood events should be filterable by recency(happened this week), emotional state and the “reason why” text containing a certain word and location.`|  |
| `Synchronize mood event deletions and edits with the database`|  |


## Mood Map
### MoodMap
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores map with pinned locations of mood events of the user or followed participants.` | `MoodHistory` |
| `Pins should correspond to the filters on the mood history of the user or mood history of followed participants` | `MoodMapActivity`  |
| `Allow the user to see the most recent mood events of participants within 5km of their current location` |  |

### MoodMapActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Displays Mood map` | `MoodMap`  |
| `Allow user to toggle between their mood map and the mood map of their friends` | `Emoticon` |
| `Allow user to filter by mood` |  |

## Profile
### Profile
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores username,display name, password, personal info, mood history, follower list, following manager and user settings(public/private, notifications enabled/disabled) of a particular participant` | `MoodHistory` |
|  | `FollowerManager` |
|  | `LoginActivity` |
|  | `ProfileManagerActivity` |
|  | `ProfileActivity` |
|  | `Dashboard` |
|  | `PersonalMoodHistoryActivity` |

### ProfileActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Display profile photo, display name, follower count and following count of participant(that is not the user)` | `Profile` |
| `Display following status Send Request(Unfollowed)/Pending/Following` |  |
| `Send Request view must be clickable and when clicked must send follow request to user` |  |
| `Shows mood history of participant if they are followed, an image of a lock otherwise` |  |
| `Allow user to log out at the press of a button` |  |

### ProfileManagerActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Displays username, profile photo, display name, follower count and following count of user` | `Profile` |
| `Allow user to edit their personal info` | `PublicPopoupActivity` |
| `Allow user to toggle their account between Public and Private by pressing a toggle button` |  |
| `Allow user to toggle notifications to be enabled/disabled by pressing a toggle button` |  |
| `Allow user to log out at the press of a button` |  |

### PublicPopoupActivity
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Prompts the user to confirm if they want to go public by pressing Yes or No buttons` | `ProfileManagerActivity` |


## Follower Manager
### FollowerManager
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Contains a list of participants that follow the user and a list of participants the user follows` | `MoodEvent` |
| `Fetches and sends follow requests to and from the database` | `MoodHistory` |
| `Adds follower to the follower list and updates the follower’s following list when a request is accepted` | `Profile` |
| `Deletes a follow request when accepted or declined.` |  |


## Emoticon
### Emoticon
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores emoticon image` | `MoodEvent` |
|  | `MoodMapActivity` |






















