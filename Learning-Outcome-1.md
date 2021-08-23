# Learning Outcome 1: Unreal C++ Multiplayer Master course.

## Section 1: Connecting Players

Things I learned during this section:

### _**1. Connecting multiple players locally through the editor.**_

You do this by going to `Three vertical dots next to play -> Multiplayer Options -> Net Mode = Play as Listen Server && Three vertical dots -> Multiplayer Options -> Number of Players = [Number of players, duh] & Press play`

### _**2. Connecting multiple players locally through the command line.**_

**Command structure:** `"[Path to UnrealEditor.exe]" "[Path to project .uproject file]" [Extra params]`

**Example command:** `"C:\Program Files\Epic Games\UE_5.0EA\Engine\Binaries\Win64\UnrealEditor.exe" "C:\Repositories\03_Online_Multiplayer\PuzzlePlatforms\PuzzlePlatforms.uproject" /Game/ThirdPersonCPP/Maps/ThridPersonExampleMap -server -log`

`/Game/ThirdPersonCPP/Maps/ThridPersonExampleMap` is used to load a game map. Can also be replaced by an ip address when you use `-game` as the next parameter.

`-server` is used to start as a server. You can also use `-game` to start as a client.

`-log` is used to get more output from the console.

### _**3. How to replicate AActor's and the movement by using `SetReplicates(true)` & `SetReplicatesMovement(true)`.**_

**Begin play of an actor in the scene:**

```cpp
void AMovingPlatform::BeginPlay()
{
    Super::BeginPlay();
    
    // Check if the actor has authority
    if (HasAuthority())
    {
        SetReplicates(true);
        SetReplicateMovement(true);
    }
}
```

### _**4. Hosting & Joining servers with ServerTravel & ClientTravel.**_

**Hosting a server with ServerTravel:**

ServerTravel is called in the game instance.

> GameInstance: high-level manager object for an instance of the running game. Spawned at game creation and not destroyed until game instance is shut down. Running as a standalone game, there will be one of these. Running in PIE (play-in-editor) will generate one of these per PIE instance.

```cpp
void UPuzzlePlatformsGameInstance::Host()
{
    // Getting the current world. UWorld has the travel function
    UWorld* World = GetWorld();

    // Ensure that World is not a null pointer
    if (!ensure(World != nullptr)) return;
    
    // Travel with all the connected clients to a new map.
    World->ServerTravel("/Game/ThirdPersonCPP/Maps/ThirdPersonExampleMap");
}
```

**Joining a server with ClientTravel:**

ServerTravel is called in the game instance.

> GameInstance: high-level manager object for an instance of the running game. Spawned at game creation and not destroyed until game instance is shut down. Running as a standalone game, there will be one of these. Running in PIE (play-in-editor) will generate one of these per PIE instance.

```cpp
void UPuzzlePlatformsGameInstance::Join(const FString& Address)
{
    // Getting the player controller. 
    APlayerController* PlayerController = GetFirstPlayerController();

    // Ensure that PlayerController is not a null pointer
    if (!ensure(PlayerController != nullptr)) return;
    
    // Connects the client to the specified IP Adress
    PlayerController->ClientTravel(Address, ETravelType::TRAVEL_Absolute);
}
```

## Section 2: Menu System

Things I learned during this section:

### _**1. How to include UMG into the project.**_

To include UMG into our project we need to add UMG to the dependency list in [ProjectName].Build.cs.

```cs
using UnrealBuildTool;

public class PuzzlePlatforms : ModuleRules
{
	public PuzzlePlatforms(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay", "UMG" });
	}
}
```

### _**2. How to create UI with UMG.**_

To create a UI widget you need to do the following:

`Content Browser -> Right Click -> User Interface -> Widget Blueprint.`

### _**3. How to access the UI classes in C++**_

To access the new created blueprint we need to add some headers to the cpp file:

```cpp
#include "UObject/ConstructorHelpers.h" // This holds the FClassFinder.
#include "Blueprint/UserWidget.h"
```

We can find a specific class by using this code:

```cpp
//.h file
private:
	TSubclassOf<class UUserWidget> MenuClass;

// .cpp file
UPuzzlePlatformsGameInstance::UPuzzlePlatformsGameInstance(const FObjectInitializer & ObjectInitializer)
{
	UE_LOG(LogTemp, Warning, TEXT("GameInstance Constructor"));

        // Find the widget at "Game/MenuSystem/WBP_MainMenu" and store it in a new variable called MenuBPClass
	ConstructorHelpers::FClassFinder<UUserWidget> MenuBPClass(TEXT("/Game/MenuSystem/WBP_MainMenu"));
     
        // null pointer check
	if (!ensure(MenuBPClass.Class != nullptr)) return;

        // Assign the class of the found class to the UUserWidget variable
	MenuClass = MenuBPClass.Class;
}
```

### _**4. Display a widget to the viewport in C++.**_

```cpp
void UPuzzlePlatformsGameInstance::LoadMenu()
{
	if (!ensure(MenuClass != nullptr)) return;

        // Create the widget
	UUserWidget* Menu = CreateWidget<UUserWidget>(this, MenuClass);
	if (!ensure(Menu != nullptr)) return;

        // Add the widget to the viewport
	Menu->AddToViewport();
}
```

## Section 3: Online Multiplayer

Things I learned during this section:

### _**1. How to use the Online Subsystem in Unreal Engine.**_

The Online Subsystem is a collection of interfaces that you can use to easily implement different online services into your game.

You can get the IOnlineSubsystem like this:

```cpp
void UPuzzlePlatformsGameInstance::Init()
{
	IOnlineSubsystem* Subsystem = IOnlineSubsystem::Get();
	if (Subsystem != nullptr) {
		UE_LOG(LogTemp, Warning, TEXT("Found subsystem %s"), *Subsystem->GetSubsystemName().ToString());
	}
	else {
		UE_LOG(LogTemp, Warning, TEXT("Found no subsystem"));
	}
}
```

### _**2. How to use the NULL subsystem for testing**_

The NULL subsystem is a blanc subsystem primarily used for local testing. We can use the NULL subsystem by adding the following lines to the DefaultEngine.ini file:

```ini
[OnlineSubsystem]
DefaultPlatformService=NULL
```

### _**3. How to use the Steam Online Subsystem**_

We can enable the Steam OSS by replacing the previous lines with this:

```ini
[/Script/Engine.GameEngine]
+NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="OnlineSubsystemSteam.SteamNetDriver",DriverClassNameFallback="OnlineSubsystemUtils.IpNetDriver")

[OnlineSubsystem]
DefaultPlatformService=Steam

[OnlineSubsystemSteam]
bEnabled=true
SteamDevAppId=480

[/Script/OnlineSubsystemSteam.SteamNetDriver]
NetConnectionClassName="OnlineSubsystemSteam.SteamNetConnection"
```

We also need to add the Steam Networking plugin into the project from the plugins tab.

### _**4. How to create, find, destroy and join sessions.**_

**Creating sessions**

Setting up the event delegate for when the session is correctly created:

```cpp
void UPuzzlePlatformsGameInstance::Init()
{
	IOnlineSubsystem* Subsystem = IOnlineSubsystem::Get();
	if (Subsystem != nullptr) {
		UE_LOG(LogTemp, Warning, TEXT("Found subsystem %s"), *Subsystem->GetSubsystemName().ToString());
		SessionInterface = Subsystem->GetSessionInterface();
		if (SessionInterface.IsValid()) {
			SessionInterface->OnCreateSessionCompleteDelegates.AddUObject(this, &UPuzzlePlatformsGameInstance::OnCreateSessionComplete); // THIS LINE
		}
	}
	else {
		UE_LOG(LogTemp, Warning, TEXT("Found no subsystem"));
	}
}
```

Creating the session when clicking on host

```cpp
void UPuzzlePlatformsGameInstance::Host()
{
	if (SessionInterface.IsValid())
	{
		FOnlineSessionSettings SessionSettings;
		SessionInterface->CreateSession(0, TEXT("My Session Game"), SessionSettings);
	}
}
```

Traveling to the right map when the session is successfully created:

```cpp
void UPuzzlePlatformsGameInstance::OnCreateSessionComplete(FName SessionName, bool Success)
{
	if (!Success)
	{
		UE_LOG(LogTemp, Warning, TEXT("Could not create session"));
		return;
	}

	if (Menu != nullptr)
	{
		Menu->Teardown();
	}

	UEngine* Engine = GetEngine();
	if (!ensure(Engine != nullptr)) return;

	Engine->AddOnScreenDebugMessage(0, 2, FColor::Green, TEXT("Hosting"));

	UWorld* World = GetWorld();
	if (!ensure(World != nullptr)) return;

	World->ServerTravel("/Game/ThirdPersonCPP/Maps/ThirdPersonExampleMap?listen");
}
```

**Destroying sessions**

We add a event to the init function above:

```cpp
SessionInterface->OnDestroySessionCompleteDelegates.AddUObject(this, &UPuzzlePlatformsGameInstance::OnCreateSessionComplete);
```
Destroy the created session by name

```cpp
SessionInterface->DestroySession(TEXT("My Session Game"));
```

**Joining sessions**

You can join sessions by doing this:

```cpp
SessionInterface->JoinSession(0, [SESSION_NAME], [Search result])
```

Finding is excluded from this document since it is a lot of code.

### _**5. How to use Seamless travel**_

To enable Seamless travel, we need to add a transition map to the project settings and right before we use `World->ServerTravel()` set `bUseSeamlessTravel = true`.

Normal map change flow: `ServerTravel -> All clients disconnect -> ServerTravel complete -> Clients connect`

Seamless travel flow: `ServerTravel -> Clients travel to transition map -> Server loads new map -> Clients travel to new map`

## Section 4: State Synchronisation

Things I learned during this section:

### _**1. Remote procedure calls (RPC's)**_

Direct quote from [here.](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/Networking/Actors/RPCs/)

> RPCs (Remote Procedure Calls) are functions that are called locally, but executed remotely on another machine (separate from the calling machine).
>
> RPC functions can be very useful and allow either the client or the server to send messages to each other over a network connection.
>
> The primary use case for these features are to do unreliable gameplay events that are transient or cosmetic in nature. These could include events that do things such as play sounds, spawn particles, or do other temporary effects that are not crucial to the Actor functioning. Previously these types of events would often be replicated via Actor properties.

### _**2. How to use RPC's to execute code remotely. (Basically calling a move function on the client side and validating and executing the movement code on the server side.)**_

Using RPC's for moving. The client calls the RPC function and the the input gets validated and the code gets executed on the server.

```cpp

//.h file
UFUNCTION(Server, Reliable, WithValidation) // Code is executed on the server, call NEEDS to arrive at the server, input needs to get validated
void Server_MoveForward(float Value);

UFUNCTION(Server, Reliable, WithValidation)
void Server_MoveRight(float Value);

//.cpp file
// Every function declaration in the header gets 2 functions: Implementation and Validation

void AGoKart::Server_MoveForward_Implementation(float Value)
{
	Throttle = Value;
}

bool AGoKart::Server_MoveForward_Validate(float Value)
{
        // Checks if the value is within -1 and 1
	return FMath::Abs(Value) <= 1;
}

void AGoKart::Server_MoveRight_Implementation(float Value)
{
	SteeringThrow = Value;
}

bool AGoKart::Server_MoveRight_Validate(float Value)
{
	return FMath::Abs(Value) <= 1;
}

```

### _**3. How to replicate properties.**_

To replicate values we need to set bReplicates to true in the actor.

To replicate properties we need to mark them with `UPROPERTY(Replicated)`
We also need to add a new function called GetLifetimeReplicatedProps.
To trigger the replication process we just need to change the value of the properties on the server.

```cpp
//.h file
UPROPERTY(Replicated)
FVector ReplicatedLocation;

UPROPERTY(Replicated)
FRotator ReplicatedRotation;

//.cpp file
void AGoKart::GetLifetimeReplicatedProps(TArray< FLifetimeProperty > & OutLifetimeProps) const
{
	Super::GetLifetimeReplicatedProps(OutLifetimeProps);
	DOREPLIFETIME(AGoKart, ReplicatedLocation); 
	DOREPLIFETIME(AGoKart, ReplicatedRotation);
}
```

We can also trigger code on replication using `UPROPERTY(ReplicatedUsing=[Ufunction function name])`.

```cpp
//.h file
UPROPERTY(ReplicatedUsing=OnRep_ReplicatedTranform)
FTransform ReplicatedTranform;

UFUNCTION()
void OnRep_ReplicatedTranform();

//.cpp file
void AGoKart::GetLifetimeReplicatedProps(TArray< FLifetimeProperty > & OutLifetimeProps) const
{
	Super::GetLifetimeReplicatedProps(OutLifetimeProps);
	DOREPLIFETIME(AGoKart, ReplicatedTranform); 
}

void AGoKart::OnRep_ReplicatedTranform()
{
	SetActorTransform(ReplicatedTranform);
}
```

### Section 4 Video

[Video](https://youtu.be/ylgR-JI0iUQ)

The other 3 sections are not really interesting for a video. Most of it is implemented in LO 2.