# Learning Outcome 1: Unreal C++ Multiplayer Master course.
## Section 1: Connecting Players

Things I learned during this section:
1. Connecting multiple players locally through the editor.
2. Connecting multiple players locally through the command line.

**Command structure:** `"[Path to UnrealEditor.exe]" "[Path to project .uproject file]" [Extra params]`

**Example command:** `"C:\Program Files\Epic Games\UE_5.0EA\Engine\Binaries\Win64\UnrealEditor.exe" "C:\Repositories\03_Online_Multiplayer\PuzzlePlatforms\PuzzlePlatforms.uproject" /Game/ThirdPersonCPP/Maps/ThridPersonExampleMap -server -log`

`/Game/ThirdPersonCPP/Maps/ThridPersonExampleMap` is used to load a game map. Can also be replaced by an ip address when you use `-game` as the next parameter.

`-server` is used to start as a server. You can also use `-game` to start as a client.

`-log` is used to get more output from the console.

3. How to replicate AActor's and the movement by using `SetReplicates(true)` & `SetReplicatesMovement(true)`.
4. Hosting & Joining servers with ServerTravel & ClientTravel.

## Section 2: Menu System

Things I learned during this section:
1. How to include UMG into the project.
2. How to create UI with UMG.
3. How to access the UI classes in C++
4. How to use interfaces in Unreal Engine.

Video:

Code:

## Section 3: Online Multiplayer

Things I learned during this section:
1. How to use the Online Subsystem in Unreal Engine.
2. How to use the NULL subsystem for testing
3. How to use the Steam Online Subsystem
4. How to create, find, destroy and join sessions.
5. How to use Seamless travel

Video:

Code:

## Section 4: State Synchronisation

Things I learned during this section:
1. Remote procedure calls (RPC's)
2. How to use RPC's to execute code remotely. (Basically calling a move function on the client side and validating and executing the movement code on the server side.)
3. How to replicate properties.

Video:

Code: