### MoodEvent
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Tracking mood events and their associated information(date and time, emotional state, trigger(optional), emotional state(optional), reason(photo and/or textual), location(optional) and social situation).` | `MoodHistory` |
| `Emotional state should be from a preset selection of states` | `FollowerManager` |
| `Social situation must be from a preset selection of situations(alone, with one other person, with two to several people, or with a crowd)`| `Emoticon` |
| `Enforce size of photo to be less than 65536 bytes` |  |

### MoodHistory
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Listing user’s mood events or the most recent mood events of the participants a user follows` | `MoodEvent` |
| `Displaying additional information of a mood on demand` | `Profile` |
| `Facilitating the editing and deletion of mood events.`| `MoodMap` |
| `Stores list of mood events that should be sorted by date and time in reverse chronological order`| `FollowerManager` |
| `List of mood events should be filterable by recency(happened this week), emotional state and the “reason why” text containing a certain word.`|  |
| `Synchronize mood event deletions and edits with the database`|  |

### MoodMap
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores map with pinned locations of mood events of the user or followed participants.` | `MoodHistory` |
| `Pins should correspond to the filters on the mood history of the user or mood history of followed participants` |  |
| `Allows the user to see the most recent mood events of participants within 5km of their current location` |  |

### Profile
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores username, password, personal info, mood history, follower list, following manager and user settings(public/private, notifications enabled/disabled) of a particular participant` | `MoodHistory` |
|  | `FollowerManager` |

### FollowerManager
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Contains a list of participants that follow the user and a list of participants the user follows` | `MoodEvent` |
| `Fetches and sends follow requests to and from the database` | `MoodHistory` |
| `Adds follower to the follower list and updates the follower’s following list when a request is accepted` | `Profile` |
| `Deletes a follow request when accepted or declined.` |  |

### Emoticon
| Responsibilities      | Collaborators         |
| --------------------- | --------------------- |
| `Stores emoticon image` | `MoodEvent` |

