# Purrfect Fit — Group 37

**CS 2114 | Project 3 | Deliverable 5 — Final Build & Lightning Demo**

**Team:** Lovesh Kataria (Model), Amelia Vasquez Rosario (View), Ari Bajaj (Controller)

## Overview

Purrfect Fit is a Java boutique game where players interpret customer dialogue and select the correct hat, top, and shoes from three choices per category.

A custom singly-linked FIFO queue manages three waiting customers. Correct outfits earn 10 points, and players must complete the required number of outfits before the level timer expires. The game contains 15 progressively harder levels.

Customers have randomly assigned personalities that determine their dialogue. Each personality has a distinct dialogue template that includes the customer's required clothing items and remains under 80 characters.

The application follows the Model-View-Controller (MVC) architecture.

## How to Run

### Model and Tests

The Model is in `purrfectfit.model` and runs independently of the GUI.

Compile the program using Maven:

`mvn compile`

Run the JUnit tests using the project's configured test runner or Maven:

`mvn test`

The tests cover the Queue, customer generation, clothing, outfits, personality-specific dialogue, scoring, timing, and progression.

**Test status:** All Model tests pass with zero failures and zero errors. `LinkedQueueTest` also verifies FIFO order after interleaved enqueue and dequeue operations.

### View and Controller

The View is in purrfectfit.view (or, purrfectfit/view if you consider the folders)
and it's dependent on the Controller, as the Controller communicates with the
Model and translates that information for the View to display.

The View can be run/started up through Maven via:

`mvn exec:java`

---

## Reflection

### Changes From Specification

| Area | Specification → Implementation | Reason |
|---|---|---|
| Level progression | General `startLevel(int)` → Level 1 only; `retryLevel()` and `nextLevel()` handle subsequent transitions | Prevent unauthorized progression |
| Outfit validation | Check correctness → Also reject items outside displayed options | Enforce rules independently of GUI |
| Incomplete submissions | Reject incomplete outfits → Constructor validates items; `submitOutfit(null)` returns `INVALID` | Protect game state |
| Timing | Model-owned timer → Injectable `LongSupplier` clock, preserved final time, dialogue-time exclusion | Deterministic tests and fair gameplay |
| Dialogue | AI and fallback generators planned → Enhanced personality-specific dialogue implemented; external AI dropped | API costs and unreliable adherence to dialogue constraints |
| Hints | AI-generated hints planned → Removed from final scope | Avoid external dependencies and unreliable responses |
| Tests | Planned test cases → Passing JUnit tests across Model classes | Verify logic without the View |
| Methods | Needed to add a few extra methods for Controller classes | Handle input and output separately |

The implementation also standardizes the outfit to three categories (`HAT`, `TOP`, `SHOES`) and uses three displayed options per category, resolving inconsistencies in the specification.

### Non-Trivial Feature: Personality-Based Dialogue

The D3 plan proposed AI-generated customer dialogue with two additional hint requests per level.

External AI integration was dropped because the API required paid access and testing showed inconsistent adherence to dialogue constraints. After approximately 50–100 conversational test attempts, responses sometimes exceeded character limits or failed to follow the required conversation boundaries.

Instead, the project implemented enhanced personality-based dialogue, avoiding external API dependencies.

Each customer is randomly assigned one of four personalities: `AGGRESSIVE`, `KIND`, `IMPATIENT`, or `RESPECTFUL`. Each personality has a distinct fixed dialogue template that dynamically includes the three required clothing items.

The dialogue templates were refined in D5 to distinguish hostility, friendliness, urgency, and formality while keeping each generated dialogue under 80 characters.

### Model/View Separation

The Model has no Swing dependencies. `GameModel` owns gameplay rules, timing, scoring, and the customer queue. `LinkedQueue<T>` handles FIFO operations.

The Controller is responsible for passing player actions to the Model and updating the View. Model tests run without constructing GUI components.

Amelia initially wanted to have the swing timer implemented in the view, but upon further consideration the controller now has it implemented. As such, the controller now has a swing dependency.

The controller also utilizes methods present within the view to pass back and
verify with the model, and such is the loop.

The dialogue system allows dialogue generation without changing core gameplay logic. No additional Model classes or method signatures were changed from D3.

The original prediction that Queue, clothing, and outfit classes would remain unchanged was maintained. The main difference from the D3 plan was dropping external AI integration.

The `DialogueGenerator` interface separates dialogue generation from customer generation and gameplay. The personality-specific dialogue templates could be refined in `FallBackDialogueGenerator` without modifying `GameModel`, `Customer`, the Controller, or the View.

### Unknowns From Scope

| Owner | Original unknown | Current status |
|---|---|---|
| Lovesh | Separating Model and View | Model implemented independently; integrated |
| Amelia | Customer visualization, music, visible timer | Fully implemented. |
| Ari | Timer functions and customer randomization | Timer and customer randomization logic implemented easily |

### Missing or Unverified Functionality

- External AI dialogue and additional hint requests were dropped; personality-based dialogue is available.
- All Model tests pass.
- No known Model bugs or failing tests remain.
- Randomized customer names were dropped from the final scope.
- Whether the cat bases are independent of the personalities, and if they aren't, they must become independent of the personalities and randomize accordingly.

---

## Next Steps

### Remaining MVP Work

| Priority | Task | Owner |
|---|---|---|
| 1 | Finish minimal playable View | Amelia |
| 2 | Connect View and Model through Controller | Ari |
| 3 | Integrate and test full gameplay | Everyone |
| 4 | Test bad inputs and resolve crashes | Everyone |
| 5 | Expand fallback dialogue with personality-specific responses — Completed | Lovesh |
| 6 | Test new personality-specific dialogue — Completed | Lovesh |
| 7 | Finalize README and submission | Everyone |

### D4 Feature Decision: Personality-Based Dialogue

**Original proposed feature:** AI-generated dialogue with two additional hint requests per level.

**D4 decision:** External AI integration was dropped because of API costs and inconsistent responses during testing. Personality-based dialogue replaced the original proposed feature, and additional hint requests were removed from the final scope.

**D3 predicted changes:**

| Class | Specific changes |
|---|---|
| `GameModel` | Add `remainingHints`; modify `initializeLevel()` to reset it; add `requestHint()` and `getRemainingHints()` |
| `CustomerGenerator` | Add `generateAdditionalHint(Customer)` and reuse fallback handling |
| `AIDialogueGenerator` | Implement `generateDialogue(Customer)` and additional-hint generation |
| `Customer` | Add hint history if required to avoid duplicate clues |
| `FallBackDialogueGenerator` | Add fallback support for additional hints |
| `InputHandler` | Add an `onHintRequested()` action |
| `OutputHandler` | Update `refreshGame()` to display hint state |
| `GameScreen` | Add a hint button and remaining-hints display |

**Expected unchanged classes:** `LinkedQueue`, `ClothingItem`, `ClothingCategory`, `Outfit`, `ClothingCatalog`, `Personality`, `GameStatus`, and `SubmissionResult`.

**Actual Model changes:** No additional Model classes or method signatures were changed from D3. External AI integration was dropped, and fallback dialogue was retained. In D5, `FallBackDialogueGenerator.generateDialogue(Customer)` was revised to provide more distinct personality-specific dialogue templates while maintaining the character limit and required clothing names.

**Owners:** Lovesh — Model and tests; Ari — Controller; Amelia — View.

**Status:** Personality-based dialogue implemented; external AI and additional hint requests dropped.

### Stretch Goals

- **Implemented:** Expanded personality-specific fallback dialogue with distinct responses for all four personalities and a character limit below 80 characters.
- **Drop:** External AI integration, randomized customer names, monetary system, tips, purchasable decorations, and upgrades.

### Final Build Tests

**Model — Lovesh**

- All existing Model JUnit tests pass.
- `LinkedQueueTest` verifies FIFO order after interleaved enqueue and dequeue operations.
- `FallBackDialogueGeneratorTest` verifies personality-specific dialogue for all four personalities, required clothing names, and the character limit.
- `CustomerGeneratorTest` verifies customer generation and fallback dialogue handling.

**Controller — Ari:** Test hint-button actions, repeated clicks, and rejected requests.

**View — Amelia:** Test hint display, remaining count, and failure feedback.

**Integration — Everyone:** Test the complete MVP and all bad inputs from the scope: incomplete outfits, incorrect selections, repeated submissions, expired submissions, and attempts to bypass FIFO order.

### Final Demo — Model Contribution

The three-minute demo will demonstrate normal gameplay, including personality-based customer dialogue, outfit submission, and scoring.

The Model portion will demonstrate that gameplay functions without external AI services.

---

## Attribution

### Model Source Files

| File | Contributor | Contribution |
|---|---|---|
| `GameModel.java` | Lovesh | Developed, revised, tested |
| `LinkedQueue.java` | Lovesh | Developed, revised, tested |
| `ClothingItem.java` | Lovesh | Developed, tested |
| `ClothingCategory.java` | Lovesh | Developed, tested |
| `Outfit.java` | Lovesh | Developed, tested |
| `ClothingCatalog.java` | Lovesh | Developed, tested |
| `Customer.java` | Lovesh | Developed, tested |
| `CustomerGenerator.java` | Lovesh | Developed, tested |
| `Personality.java` | Lovesh | Developed, tested |
| `DialogueGenerator.java` | Lovesh | Developed, reviewed |
| `FallBackDialogueGenerator.java` | Lovesh | Developed, revised, tested |
| `GameStatus.java` | Lovesh | Developed, tested |
| `SubmissionResult.java` | Lovesh | Developed, tested |

### Model Test Files

| File | Contributor | Contribution |
|---|---|---|
| `GameModelTest.java` | Lovesh | Developed and tested |
| `LinkedQueueTest.java` | Lovesh | Developed and tested |
| `ClothingItemTest.java` | Lovesh | Developed and tested |
| `ClothingCategoryTest.java` | Lovesh | Developed and tested |
| `OutfitTest.java` | Lovesh | Developed and tested |
| `ClothingCatalogTest.java` | Lovesh | Developed and tested |
| `CustomerTest.java` | Lovesh | Developed and tested |
| `CustomerGeneratorTest.java` | Lovesh | Developed and tested |
| `PersonalityTest.java` | Lovesh | Developed and tested |
| `FallBackDialogueGeneratorTest.java` | Lovesh | Developed, revised, and tested |
| `GameStatusTest.java` | Lovesh | Developed and tested |
| `SubmissionResultTest.java` | Lovesh | Developed and tested |

### View Source and Test Files

| File | Contributor | Contribution |
|---|---|---|
| `MainWindow.java` | Amelia | Developed and tested |
| `GameScreen.java` | Amelia | Developed and tested |
| `StartScreen.java` | Amelia | Developed and tested |
| `ResultsScreen.java` | Amelia | Developed and tested |
| `Layout.java` | Amelia | Developed and tested |
| `ImageButton.java` | Amelia | Developed and tested |
| `PixelTextArea.java` | Amelia | Developed and tested |
| `PixelLabel.java` | Amelia | Developed and tested |
| `Assets.java` | Amelia | Developed and tested |
| `Fonts.java` | Amelia | Developed and tested |
| `Music.java` | Amelia | Developed and tested |
| `MuteButton.java` | Amelia | Developed and tested |

### Controller Source and Test Files

| File | Contributor | Contribution |
|---|---|---|
| `InputHandler.java` | Ari | Developed and tested |
| `OutputHandler.java` | Ari | Developed and tested |
| `LevelLoader.java` | Ari | Developed and tested |
| `Game.java` | Ari | Developed and tested |

### GenAI Notes

**Lovesh:** Used GenAI to make sure code is consistent with each other and everything in rubric is followed.

**Amelia:** Used GenAI to help with the implementation of the assets
and music atop the view files that were previously created.

**Ari:** I did not use GenAI.

---

## D5 Verification

| Requirement | Status |
|---|---|
| Independent Queue-backed Model | Implemented |
| Passing Model and Queue JUnit tests | Confirmed passing |
| Interleaved enqueue/dequeue FIFO test | Implemented |
| Known Model bugs | None reported |
| External AI integration | Dropped; explained in Reflection |
| Additional hint requests | Dropped |
| Personality-based dialogue | Implemented |
| Expanded personality-specific dialogue | Implemented and tested |
| View through Controller | Reported passing in D5 |
| MVP runs without crashing | Reported passing in D5 |
| Scope bad-input cases survive | Integrated and passing |
| Reflection and final build plan | Documented |
| Complete file attribution | Updated for D5 |
| GenAI notes | Completed |
