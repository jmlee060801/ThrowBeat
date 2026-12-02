# ThrowBeat — Final Prototype

## Overview

ThrowBeat is a Java Swing music-queue application that allows users to organize songs, manage a playback queue, and interact with their music library. The application uses a custom singly linked FIFO queue and follows the Model-View-Controller (MVC) architecture.

**Note:** ThrowBeat simulates playback rather than playing actual audio. Selecting **Play Next** advances the displayed current-song state.

## Features

### Core Functionality
- **Song Library:** Displays the available songs users can select and add to their queue.
- **Custom FIFO Queue:** Uses a custom singly linked queue to manage songs in the order they are added.
- **Add Selected Song:** Adds the selected library song to the waiting queue.
- **Play Next:** Advances to the next song in the queue and updates the displayed current song.
- **Repeat One:** When enabled, Play Next returns the currently playing song without consuming the waiting queue. If no song is currently playing, Play Next can start the first waiting song.

### D4 Stretch Goals Completed
- **Shuffle Queue:** Randomly rearranges waiting songs while preserving the number of songs and duplicates. The current song is not changed. The resulting order is not guaranteed to differ every time.
- **Like / Unlike Songs:** Allows users to toggle a song's liked status. Liked songs are identified with a heart in the library. Likes do not affect shuffle or playback priority.
- **Create Custom Moods:** Allows users to assign a mood to a library song, including Happy, Sad, Chill, and Workout, using the Save Song Mood functionality.
- **Mood-Based Smart Queue:** Allows users to select a mood and generate a queue containing matching songs while preserving songs already in the queue.

## Architecture

ThrowBeat uses the Model-View-Controller (MVC) design pattern:

- **Model:** Manages the song library, queue, current song, mood assignments, and liked-song information.
- **View:** Displays the graphical user interface, song library, queue, and playback information.
- **Controller:** Handles user interactions and connects the View to the Model.
- **SongQueue:** Implements the custom singly linked FIFO queue.
- **Song:** Represents individual songs and their associated information.
- **Mood:** Represents the available mood categories.
- **ThrowBeatApp:** Initializes and launches the application.

The Model, Song, and SongQueue classes are independent of Swing, allowing the application's core logic to be tested without launching the graphical interface.

## How to Compile and Run

### Requirements
- Java Development Kit (JDK) 17 or later
- Apache Maven
- Eclipse or another Java IDE (optional)

### Importing the Project in Eclipse
1. Open Eclipse.
2. Select **File → Import → Maven → Existing Maven Projects**.
3. Select the folder containing the project's `pom.xml`.
4. Finish the import and allow Maven to update the project.
5. Locate `ThrowBeatApp.java`.
6. Right-click the file and select **Run As → Java Application**.

### Running from the Command Line

Open a terminal in the project directory containing `pom.xml`.

Compile the project:

```bash
mvn clean compile
```

Run the application:

```bash
mvn exec:java -Dexec.mainClass="ThrowBeatApp"
```

If the Maven Exec plugin is not configured in `pom.xml`, run `ThrowBeatApp` through Eclipse or use the project's configured Java application run command.

### Running the Tests

Run the complete JUnit test suite:

```bash
mvn test
```

In Eclipse, right-click the project and select **Run As → Maven test**.

To exercise the Model independently of the GUI, run `ThrowBeatModelDriver` as a Java application.

## Testing

The JUnit tests cover the queue, song validation, mood functionality, and model behavior. Important cases include:

- FIFO enqueue and dequeue behavior.
- Empty-queue operations.
- Null song insertion.
- Queue capacity limits.
- Song information and mood assignments.
- Liked and unliked song states.
- Shuffle behavior and queue preservation.
- Mood-based queue generation.
- Repeat One behavior.
- Model functionality and invalid inputs.

GUI interactions should also be checked manually, including adding songs, generating a mood-based queue, shuffling, liking and unliking songs, and advancing playback.

## Reflection

### What Changed from the Specification?

The original specification called for `Song`, a linked-node `SongQueue`, `ThrowBeatModel`, `ThrowBeatView`, `ThrowBeatController`, and `ThrowBeatApp`. We retained these main components and their responsibilities while expanding the application with additional music-management functionality.

We also added `ThrowBeatModelDriver` so the core logic could be exercised without launching the GUI. The application uses simulated playback rather than actual audio playback, allowing us to focus on queue behavior and application functionality. Additional functionality includes mood tagging, mood-based queue generation, liking and unliking songs, and shuffle.

### Did the Model Stand Alone?

The Model, Song, and SongQueue classes do not depend on Swing or directly reference the View or Controller. The Model manages the application data and logic, while the View displays information through the Controller. This allows the core functionality to be tested independently of the graphical interface.

### What Happened to the Unknowns?

**Resolved:**
- Implementing a singly linked FIFO queue using front and rear references.
- Preserving FIFO order.
- Handling null insertion, over-capacity insertion, and empty removal.
- Connecting a Swing interface through a Controller.
- Testing the Model without launching the GUI.
- Implementing shuffle, mood creation, and like/unlike functionality.

**Still open:**
- Supporting actual audio playback.
- Allowing users to import their own audio files.
- Saving song libraries and metadata between application sessions.
- Further improving the graphical interface.

## Known Limitations

- The application displays the current song but does not play actual audio.
- The song library uses demonstration data rather than allowing users to import their own files.
- Shuffle randomizes the waiting queue, but the resulting order may occasionally match its previous order.
- The GUI and Controller should be manually tested in addition to running the automated JUnit tests.

## Demo Instructions

A suggested demonstration sequence:

1. Launch ThrowBeat and show the song library.
2. Select a song and assign it a mood.
3. Like and unlike a song.
4. Select a mood and generate a mood-based queue.
5. Add additional songs to the queue.
6. Shuffle the waiting queue and demonstrate the updated order.
7. Press Play Next to advance the current song.
8. Enable Repeat One and demonstrate that the current song does not advance.
9. Disable Repeat One and advance to the next song.
10. Explain the custom FIFO queue, MVC architecture, and automated tests.

## Attribution

The following table identifies the assigned owners and summarizes their reported responsibilities. Each class and test file is listed separately. Team members should verify that the descriptions accurately reflect who implemented, revised, reviewed, or tested each file.

| Class or Test File | Team Member(s) | Contribution |
|---|---|---|
| `Song.java` | Shresta | Implemented/revised song information, including mood and liked status; reviewed and tested changes. |
| `Mood.java` | Isaac | Worked on the mood enum and reviewed its functionality. |
| `SongQueue.java` | Shresta | Worked on the custom linked FIFO queue and shuffle functionality; reviewed and tested queue behavior. |
| `ThrowBeatModel.java` | Shresta | Worked on Model functionality and integration of music-management features. |
| `ThrowBeatModelDriver.java` | Shresta / Seth | Worked on the command-line driver for testing Model functionality independently. |
| `ThrowBeatView.java` | Isaac | Worked on the Swing interface, display components, and user interactions. |
| `ThrowBeatController.java` | Seth | Worked on event handling and connecting the View with the Model. |
| `ThrowBeatApp.java` | Seth | Worked on application initialization and startup. |
| `SongTest.java` | Shresta | Worked on tests for Song behavior and validation. |
| `SongQueueTest.java` | Shresta | Worked on tests for queue operations and edge cases. |
| `MoodTest.java` | Isaac | Worked on tests for mood functionality. |
| `OptionalMoodTest.java` | Team member to confirm | Verify owner and contribution for optional mood-related tests. |
| `ClearQueueTest.java` | Team member to confirm | Verify owner and contribution for clear-queue tests. |
| `ThrowBeatModelTest.java` | Shresta | Worked on tests for Model functionality and behavior. |
| `ThrowBeatFeaturesTest.java` | All team members | Collaborated on testing and reviewing additional application features. |

## GenAI Usage Note

During development, ChatGPT was used as a supporting tool for understanding Java concepts, exploring implementation approaches, troubleshooting errors, drafting and reviewing JUnit tests, and improving project documentation. It was also used to help explain the custom linked queue and MVC architecture and consider how additional functionality could fit into the existing design.

We reviewed and tested AI-generated suggestions rather than assuming they were correct. Team members made the final implementation decisions and are responsible for understanding and verifying the submitted code. GenAI supported our development process but did not replace our own testing, collaboration, or decision-making.

## Next Steps

Potential improvements beyond the completed prototype include:

1. Implement actual audio playback.
2. Allow users to import their own audio files.
3. Add persistent storage for songs, moods, and liked-song information.
4. Continue improving the graphical interface and user experience.
