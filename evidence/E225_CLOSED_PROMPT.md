# E225 — The player is told when a shop is shut; the in-world photo failed — PARTIAL

**Status: PARTIAL. The prompt string exists, is wired into the interaction prompt, and is asserted by a suite
gate. It is **not** visually confirmed in the world: two attempts to photograph it failed, and both failures are
recorded here.**

## 1. What was built
`ADecorumPlayerCharacter::GetInteractPrompt()` now checks the clock when the selected interactable is a key vendor:
```cpp
if (!Clock->IsBusinessHours())
{
    return FormatClosedPrompt(Vendor->DisplayLabel, Clock->OpeningHour);
}
```
and the string is a pure static:
```cpp
FString ADecorumPlayerCharacter::FormatClosedPrompt(const FString& Label, int32 OpeningHour)
{
    return FString::Printf(TEXT("CLOSED - %s opens %02d:00"), *Label, OpeningHour);
}
```

## 2. Proven by test — suite grew 18 → **19**
```
Decorum.Ui.ClosedShopPrompt
  CLOSED - STONE AUTO opens 09:00
  CLOSED - CORNER CAFE opens 07:00     (zero padded)
```
**19/19 passing.**

## 3. The photo: two failed attempts, recorded
| attempt | position | result |
|---|---|---|
| 1 | 220 cm from the vendor | prompt read **"E   Open door"** — a door won the proximity contest |
| 2 | at the vendor itself | prompt read **""** — standing inside the vendor's bounds breaks the sight trace / facing test |

So the *string* is proven, but **the in-world readout is not**. What the player actually sees at a shut counter
remains unconfirmed by eye.

## 4. What the failures reveal
The interaction selector picks the **nearest** candidate regardless of interest, so a door between the player and a
counter can mask the counter's prompt. That is a real UX defect independent of this round's feature: closed shops
are not the only case where the wrong prompt wins.

## 5. Honest limits
- The visual side is **unproven**; this round did not achieve its main goal.
- The prompt only appears if the vendor wins selection; nothing guarantees that.
- The harness manipulation (teleporting) is not evidence a player standing naturally would see the same.
- Hours gating itself was proven in E224; only the surfacing is new here.

## 6. Next
Fix the **selection** problem rather than photographing around it: prefer interactive actors (vendors, stations,
NPCs) over doors when both are in reach, or weight candidates by role. Then re-attempt the photo — and the same fix
will make every other prompt more reliable.

## Files
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — closed prompt, `FormatClosedPrompt`
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — `Decorum.Ui.ClosedShopPrompt`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumClosedShot` harness
