# Netflix Content Design - writing exercise - Peter Taylor

My overall approach to creating content for a technical audience is to start with the customer/developer/reader first. I think about what the reader is trying to accomplish, and I base my content design decisions on getting the information to them as quickly and efficiently as possible. Developers in particular are very sensitive to time pressure and want to get to the root solution to their problem immediately.  

## 1: Organize the information architecture

The purpose of the information architecture is to organize the content in an intuitive way to make it more easily discoverable by the reader. 

In this exercise, there's three categories of properties with associated metadata. The first category, "player support" is representative of the number of players, and the connectivity of players. For example, "cooperative" suggests that the number of players is greater than one, but less than four, and they're are playing either locally on the same device or over a network. "Massively multiplayer online (MMO)" suggests that the number of simultaneous players may be in the hundreds or thousands and exclusively online.

The second category, "platforms" is representative of device capabilities such as processor, graphics devices, control interfaces, and display. For example, a "TV" is a large device that most likely supports multiple resolutions from SD video to 4K video but doesn't include native controller support. iOS and Android are typically on handheld mobile devices with fixed resolution/screen dimensions and touch controls only. A console may have a wider variety of display resolutions, support for a wide variety of game controllers, and includes high performance 3D graphics hardware.

The third category, "genre" is representative of game characteristics. A "shoot 'em up", or "shmup" typically has less control inputs than a first person shooter and perhaps lower graphics requirements since it's typically a spaceship/aircraft on a scrolling background. The controls for a shmup may be as simple as up/down/right/left and fire a/b, while the controls for a first person shooter will typically include movement, look, run/jump/crouch/mantle, change weapon, aim down sights (ads), fire, etc. 

There doesn't appear to be a natural hierarchical relationship between these categories. Player support is not a natural subset of platform because all platforms theoretically allow one or more player, for example. So, my approach is to give the reader flexibility to define their own information hierarchy.

To do this, we can implement a UX that allows the reader to filter down the documentation set to the documents that are relevant to them only. For example, if the reader wants to create a single player adventure RPG for mobile, they want to see developer content only for single player, iOS/Android, and adventure RPG.

This can be accomplished by storing metadata in the YAML front matter of each markdown document. For example:

```YAML
---
title: Offline player data management
player_support: 
    - single_player
    - local_area_network
    - local_and_party
    - local
platforms:
    - TV
    - PC
genres:
    - shmup
    - adventure_rpg
    - strategy_rpg
    - turn_based_rpg
---

# Offline player data management

<content goes here>
```

Then we can implement a query-based feature in the UX to allow the reader to filter the document set. For example, we provide a UX that provides a multi-checkbox control for each category. If the user selects "Single player", "Local" for player support, "Smart TV" for platform, and "Adventure RPG" for genre, the table of contents is filtered to only include documents with YAML front matter metadata that includes those properties.

In the example above, the reader would select "single player" from the first set of checkboxes, "iOS" and "Android" from the second set, and "adventure RPG" from the third. The UX generates a query such as:

```SQL
SELECT documents from GameSDKCollection
WHERE player_support == "single_player" AND (platforms == "iOS" OR platforms == "Android") AND genres == "adventure_rpg"
```

> Note that this is not compliant SQL, it's just pseudocode for demonstration purposes.

The resulting set of documents is then rendered as a table of contents. Also, since the categories are not naturally hierarchical, we implement the UX to offer the reader the choice of pivoting the table of contents by whichever dimension they choose.

For example, they can choose to view the table of contents by:

```text
> genre
  > platform
    > player support 
```

Or:

```text
> platform
  > player support
    > genre
```

## 2: Revise API documentation

I typically choose to organize API documentation by task rather than by specific function. My rationale for this approach is that the reader is consulting the documentation to learn how to perform a particular task. In this example, the task the reader wants to perform is submitting, aggregating, and reporting in-game statistics. 

Another consideration is that may want to know if it's possible to support a particular type of metric, or if a particular operation is supported on a metric. So, for efficiency we should start with this information first. And because already know what language they're coding in, it's more efficient for this to be the lowest piece of metadata used to organize the content.

So, to document the `SubmitStat API`, I'd start by documenting the concepts that the `StatItem` resource represents.  

```text
> Concepts
    > In-game statistics
        - StatItem resource ("The StatItem resource represents an in-game statistic such as coins collected or player progress. The supported statistic aggregation types are...")
        - Tutorial: Submitting statistics ("To submit statistics to the cloud service, use the SubmitStat function...")
        - Tutorial: Retrieving statistics
        - Tutorial: Clearing statistics 
```

For the reference section, I'd organize it by resource, then by function, then by programming language:

```
> GameSDK Reference
    > StatItem
        - StatItem 
          - Enumerated aggregation types (max/min/sum/latest)
        - SubmitStat (C#/objective-C/java)
        - RetrieveStat (C#/objective-C/java) (assuming this exists)
        - ClearStat (C#/objective-C/java) (assuming this exists)
```

Similarly to the first example, we could add features to the UX to allow the reader to filter the reference to their chosen programming language. 
