# The rune file

> A puzzle for the curious, and a way to show real code without publishing it. The program below is a trimmed,
> runnable miniature of OSWIN's [fetch ladder](../features/pipelines.md#the-fetch-ladder-reading-the-web-without-breaking-rules):
> try the cheapest honest route first, climb a rung only when a page is blocked, and remember per site which rungs
> are dead, retesting them after a day. It runs offline on canned responses. The key stays private; this page has
> only the encoded file, its rendering and the alphabet.

Below is a short, working piece of OSWIN, written out entirely in an invented rune script. There's no special
font and no image trick: every rune is an ordinary Unicode character that your phone, browser and editor already
know how to draw. Decode it and you get a Python program that runs.

![The 58 runes](rune-specimen.png)

## The rules

- Each rune stands for exactly one character of the original source. The same character always gets the same rune.
- Spaces and line breaks are left as they are, so the shape of the code (its indentation, its blank lines) is real.
- The script has 58 runes. Not all of them appear in the file.
- When you've decoded it, the program runs on a stock Python 3 with nothing to install and nothing to fetch.

## The file

Also as a plain text file: [`ladder.runes.py`](ladder.runes.py). A rendered copy is in
[`ladder.runes.png`](ladder.runes.png) in case your viewer struggles.

```text
∷∷∷ᐟᒥ╤◑ ᐅ◑ᒥ┣╤ ◒⊖ᐊᐊ◑⊚⋄ ⊕ᓄ ┫⊕ᓄ⊕⊖ᒥᐱ⊚◑∘

ᐟ⊚◑⊖ᐊ ⊖ ╪ᐱ⊘◒⊕┣ ╪⊖╧◑ ᒥ╤◑ ┣╤◑⊖╪◑ᒧᒥ ◐⊖╋ ᒥ╤⊖ᒥ ◐ᕈ⊚┳ᒧ∴ ⊖ᓄ ᕈᐅᐅ⊕┣⊕⊖◒ ⊚ᕈᐱᒥ◑ ᐅ⊕⊚ᒧᒥ⋄
ᒥ╤◑ᓄ ⊖ ╪◒⊖⊕ᓄ ⊚◑ᔪᐱ◑ᒧᒥ ◐⊕ᒥ╤ ᐅᐱ◒◒ ⊘⊚ᕈ◐ᒧ◑⊚ ╤◑⊖ᐊ◑⊚ᒧ⋄ ᒥ╤◑ᓄ ⊖ ┣◒⊕◑ᓄᒥ ᒥ╤⊖ᒥ ◐◑⊖⊚ᒧ ⊖
⊚◑⊖◒ ⊘⊚ᕈ◐ᒧ◑⊚ ᐟᐟᒥ◒ᒧ ᐅ⊕ᓄ╧◑⊚╪⊚⊕ᓄᒥ∘ ᐟᒧᒥᕈ╪ ⊖ᒥ ᒥ╤◑ ᐅ⊕⊚ᒧᒥ ⊚ᐱᓄ╧ ◐⊕ᒥ╤ ⊚◑⊖◒ ┣ᕈᓄᒥ◑ᓄᒥ∘
ᐟ◒◑⊖⊚ᓄ⋄ ╪◑⊚ ᒧ⊕ᒥ◑⋄ ◐╤⊕┣╤ ⊚ᐱᓄ╧ᒧ ┳◑◑╪ ╧◑ᒥᒥ⊕ᓄ╧ ⊘◒ᕈ┣┳◑ᐊ ⊖ᓄᐊ ᒧ┳⊕╪ ᒥ╤◑┫⋄ ᐱᓄᒥ⊕◒ ⊖
⊚◑ᒥ◑ᒧᒥ ◐⊕ᓄᐊᕈ◐ ◒⊖╪ᒧ◑ᒧ ⊖ᓄᐊ ᒥ╤◑╋ ╧◑ᒥ ᕈᓄ◑ ᐅ⊚◑ᒧ╤ ᒥ⊚╋∘∷∷∷

ᐅ⊚ᕈ┫ ᐊ⊖ᒥ⊖┣◒⊖ᒧᒧ◑ᒧ ⊕┫╪ᕈ⊚ᒥ ᐊ⊖ᒥ⊖┣◒⊖ᒧᒧ⋄ ᐅ⊕◑◒ᐊ

ᐟᐟ⊚ᐱᓄ╧ᒧ ≋ ◖∷⊚ᕈᐱᒥ◑∷⋄ ∷╪◒⊖⊕ᓄ∷⋄ ∷⊕┫╪◑⊚ᒧᕈᓄ⊖ᒥ◑∷◗
ᐟᐟ⊚◑ᒥ◑ᒧᒥ ≋ ⊜◷ ⋆ ⊛◔◶◶                  ⌘ ⊖ ᐊ◑⊖ᐊ ⊚ᐱᓄ╧ ╧◑ᒥᒧ ⊖ ᐅ⊚◑ᒧ╤ ᒥ⊚╋ ⊖ᐅᒥ◑⊚ ⊖ ᐊ⊖╋
ᐟᐟ⊘◒ᕈ┣┳⋈ᐟᐟᒧᒥ⊖ᒥᐱᒧ ≋ ⋐◷◶◌⋄ ◷◶⊛⋄ ◷⊜◵⋄ ◕◶⊛⋑
ᐟᐟ⊘◒ᕈ┣┳⋈ᐟᐟ┫⊖⊚┳◑⊚ᒧ ≋ ◖◖∷╬ᐱᒧᒥ ⊖ ┫ᕈ┫◑ᓄᒥ∷⋄ ∷┣╤⊖◒◒◑ᓄ╧◑∷◗⋄ ◖∷ᔭ◑⊚⊕ᐅ╋ ╋ᕈᐱ ⊖⊚◑ ╤ᐱ┫⊖ᓄ∷⋄ ∷┣⊖╪ᒥ┣╤⊖∷◗⋄
                 ◖∷◑ᓄ⊖⊘◒◑ ╬⊖ᔭ⊖ᒧ┣⊚⊕╪ᒥ∷⋄ ∷╬ᒧ⋈◐⊖◒◒∷◗◗


◍ᐊ⊖ᒥ⊖┣◒⊖ᒧᒧ
┣◒⊖ᒧᒧ ᐟ⊚⊖◐∴
    ᒧᒥ⊖ᒥᐱᒧ∴ ⊕ᓄᒥ
    ⊘ᕈᐊ╋∴ ᒧᒥ⊚


◍ᐊ⊖ᒥ⊖┣◒⊖ᒧᒧ
┣◒⊖ᒧᒧ ᐟ⊚◑ᒧᐱ◒ᒥ∴
    ᐱ⊚◒∴ ᒧᒥ⊚
    ᕈ┳∴ ⊘ᕈᕈ◒ ≋ ᐟᐅ⊖◒ᒧ◑
    ⊚ᐱᓄ╧∴ ᒧᒥ⊚ ≋ ∷∷
    ⊚◑⊖ᒧᕈᓄ∴ ᒧᒥ⊚ ≋ ∷∷
    ⊖ᒥᒥ◑┫╪ᒥᒧ∴ ◒⊕ᒧᒥ ≋ ᐅ⊕◑◒ᐊ◖ᐊ◑ᐅ⊖ᐱ◒ᒥ⋈ᐅ⊖┣ᒥᕈ⊚╋≋◒⊕ᒧᒥ◗


ᐊ◑ᐅ ┣◒⊖ᒧᒧ⊕ᐅ╋◖⊚⊖◐◗∴
    ∷∷∷∸⊳ ◖ᔭ◑⊚ᐊ⊕┣ᒥ⋄ ⊚◑⊖ᒧᕈᓄ◗∘ ᕈ┳∴ ᒧᒥᕈ╪ ╤◑⊚◑∘ ⊘◒ᕈ┣┳∴ ┣◒⊕┫⊘ ⊖ ⊚ᐱᓄ╧∘ ᒥ◑⊚┫⊕ᓄ⊖◒∴ ╧⊕ᔭ◑ ᐱ╪∘∷∷∷
    ◒ᕈ◐ ≋ ⊚⊖◐∘⊘ᕈᐊ╋∘◒ᕈ◐◑⊚◖◗
    ⊕ᐅ ⊚⊖◐∘ᒧᒥ⊖ᒥᐱᒧ ⊕ᓄ ◖◷◶◷⋄ ◷◌◶◗∴
        ⊚◑ᒥᐱ⊚ᓄ ∷ᒥ◑⊚┫⊕ᓄ⊖◒∷⋄ ∷ᓄᕈᒥ⋈ᐅᕈᐱᓄᐊ∷          ⌘ ⊖ ⊚◑⊖◒ ◷◶◷ ⊕ᒧ ᓄ◑ᔭ◑⊚ ╪ᐱᒧ╤◑ᐊ ╪⊖ᒧᒥ
    ᐅᕈ⊚ ┫⊖⊚┳◑⊚⋄ ◐╤╋ ⊕ᓄ ᐟᐟ⊘◒ᕈ┣┳⋈ᐟᐟ┫⊖⊚┳◑⊚ᒧ∴
        ⊕ᐅ ┫⊖⊚┳◑⊚ ⊕ᓄ ◒ᕈ◐∴
            ⊚◑ᒥᐱ⊚ᓄ ∷⊘◒ᕈ┣┳∷⋄ ◐╤╋
    ⊕ᐅ ⊚⊖◐∘ᒧᒥ⊖ᒥᐱᒧ ⊕ᓄ ᐟᐟ⊘◒ᕈ┣┳⋈ᐟᐟᒧᒥ⊖ᒥᐱᒧ ᕈ⊚ ⊚⊖◐∘ᒧᒥ⊖ᒥᐱᒧ ⊳≋ ◷◶◶∴
        ⊚◑ᒥᐱ⊚ᓄ ∷⊘◒ᕈ┣┳∷⋄ ᐅ∷ᒧᒥ⊖ᒥᐱᒧ⋈⋐⊚⊖◐∘ᒧᒥ⊖ᒥᐱᒧ⋑∷
    ⊕ᐅ ◒◑ᓄ◖◒ᕈ◐◗ ⊲ ◴◶∴
        ⊚◑ᒥᐱ⊚ᓄ ∷⊘◒ᕈ┣┳∷⋄ ∷ᒥᕈᕈ⋈ᒧ╤ᕈ⊚ᒥ∷
    ⊚◑ᒥᐱ⊚ᓄ ∷ᕈ┳∷⋄ ∷∷


┣◒⊖ᒧᒧ ᐟᒧᒥ⊖ᒥᒧ∴
    ∷∷∷ᐟ╪◑⊚ ᒧ⊕ᒥ◑ ⊖ᓄᐊ ⊚ᐱᓄ╧∴ ╤ᕈ◐ ᕈᐅᒥ◑ᓄ ⊕ᒥ ◐ᕈ⊚┳◑ᐊ⋄ ╤ᕈ◐ ᕈᐅᒥ◑ᓄ ⊕ᒥ ᐅ⊖⊕◒◑ᐊ⋄ ⊖ᓄᐊ ◐╤◑ᓄ∘∷∷∷

    ᐊ◑ᐅ ⋈⋈⊕ᓄ⊕ᒥ⋈⋈◖ᒧ◑◒ᐅ⋄ ┣◒ᕈ┣┳◗∴
        ᒧ◑◒ᐅ∘┣◒ᕈ┣┳⋄ ᒧ◑◒ᐅ∘ᒧ⊕ᒥ◑ᒧ ≋ ┣◒ᕈ┣┳⋄ ⋐⋑

    ᐊ◑ᐅ ⊚◑┣ᕈ⊚ᐊ◖ᒧ◑◒ᐅ⋄ ᒧ⊕ᒥ◑⋄ ⊚ᐱᓄ╧⋄ ᕈ┳◗∴
        ᒧ ≋ ᒧ◑◒ᐅ∘ᒧ⊕ᒥ◑ᒧ∘ᒧ◑ᒥᐊ◑ᐅ⊖ᐱ◒ᒥ◖ᒧ⊕ᒥ◑⋄ ⋐⋑◗∘ᒧ◑ᒥᐊ◑ᐅ⊖ᐱ◒ᒥ◖⊚ᐱᓄ╧⋄ ⋐∷ᕈ┳∷∴ ◶⋄ ∷ᐅ⊖⊕◒∷∴ ◶⋑◗
        ᒧ⊏∷ᕈ┳∷ ⊕ᐅ ᕈ┳ ◑◒ᒧ◑ ∷ᐅ⊖⊕◒∷⊐ ⊞≋ ◌
        ⊕ᐅ ᓄᕈᒥ ᕈ┳∴
            ᒧ⊏∷◒⊖ᒧᒥ⋈ᐅ⊖⊕◒∷⊐ ≋ ᒧ◑◒ᐅ∘┣◒ᕈ┣┳◖◗

    ᐊ◑ᐅ ᐊ◑⊖ᐊ◖ᒧ◑◒ᐅ⋄ ᒧ⊕ᒥ◑⋄ ⊚ᐱᓄ╧◗∴
        ∷∷∷ᐟᐅ⊖⊕◒◑ᐊ ⊛⊞ ᒥ⊕┫◑ᒧ⋄ ᓄ◑ᔭ◑⊚ ᕈᓄ┣◑ ◐ᕈ⊚┳◑ᐊ⋄ ⊖ᓄᐊ ᐅ⊖⊕◒◑ᐊ ◐⊕ᒥ╤⊕ᓄ ᒥ╤◑ ⊚◑ᒥ◑ᒧᒥ ◐⊕ᓄᐊᕈ◐∘∷∷∷
        ᒧ ≋ ᒧ◑◒ᐅ∘ᒧ⊕ᒥ◑ᒧ∘╧◑ᒥ◖ᒧ⊕ᒥ◑⋄ ⋐⋑◗∘╧◑ᒥ◖⊚ᐱᓄ╧⋄ ⋐⋑◗
        ⊚◑┣◑ᓄᒥ ≋ ᒧ◑◒ᐅ∘┣◒ᕈ┣┳◖◗ ∸ ᒧ∘╧◑ᒥ◖∷◒⊖ᒧᒥ⋈ᐅ⊖⊕◒∷⋄ ∸ᐟᐟ⊚◑ᒥ◑ᒧᒥ◗ ⊲ ᐟᐟ⊚◑ᒥ◑ᒧᒥ
        ⊚◑ᒥᐱ⊚ᓄ ᒧ∘╧◑ᒥ◖∷ᐅ⊖⊕◒∷⋄ ◶◗ ⊳≋ ⊛ ⊖ᓄᐊ ᒧ∘╧◑ᒥ◖∷ᕈ┳∷⋄ ◶◗ ≋≋ ◶ ⊖ᓄᐊ ⊚◑┣◑ᓄᒥ


┣◒⊖ᒧᒧ ᐟᐅ◑ᒥ┣╤◑⊚∴
    ᐊ◑ᐅ ⋈⋈⊕ᓄ⊕ᒥ⋈⋈◖ᒧ◑◒ᐅ⋄ ⊚ᐱᓄ╧ᒧ⋄ ┣◒ᕈ┣┳◗∴
        ᒧ◑◒ᐅ∘⊚ᐱᓄ╧ᒧ⋄ ᒧ◑◒ᐅ∘ᒧᒥ⊖ᒥᒧ ≋ ⊚ᐱᓄ╧ᒧ⋄ ᐟᒧᒥ⊖ᒥᒧ◖┣◒ᕈ┣┳◗

    ᐊ◑ᐅ ᐅ◑ᒥ┣╤◖ᒧ◑◒ᐅ⋄ ᐱ⊚◒◗∴
        ᒧ⊕ᒥ◑ ≋ ᐱ⊚◒∘ᒧ╪◒⊕ᒥ◖∷◿∷◗⊏⊜⊐
        ⊚◑ᒧ ≋ ᐟ⊚◑ᒧᐱ◒ᒥ◖ᐱ⊚◒◗
        ᐅᕈ⊚ ⊚ᐱᓄ╧ ⊕ᓄ ᐟᐟ⊚ᐱᓄ╧ᒧ∴
            ⊕ᐅ ⊚ᐱᓄ╧ ╽≋ ᐟᐟ⊚ᐱᓄ╧ᒧ⊏∸◌⊐ ⊖ᓄᐊ ᒧ◑◒ᐅ∘ᒧᒥ⊖ᒥᒧ∘ᐊ◑⊖ᐊ◖ᒧ⊕ᒥ◑⋄ ⊚ᐱᓄ╧◗∴
                ⊚◑ᒧ∘⊖ᒥᒥ◑┫╪ᒥᒧ∘⊖╪╪◑ᓄᐊ◖ᐅ∷⋐⊚ᐱᓄ╧⋑∴ᒧ┳⊕╪╪◑ᐊ∷◗
                ┣ᕈᓄᒥ⊕ᓄᐱ◑
            ⊚⊖◐ ≋ ᒧ◑◒ᐅ∘⊚ᐱᓄ╧ᒧ⊏⊚ᐱᓄ╧⊐◖ᐱ⊚◒◗
            ⊕ᐅ ⊚⊖◐ ⊕ᒧ ᐟᓄᕈᓄ◑∴                     ⌘ ᓄᕈ ᕈᐅᐅ⊕┣⊕⊖◒ ⊚ᕈᐱᒥ◑ ᐅᕈ⊚ ᒥ╤⊕ᒧ ᒧ⊕ᒥ◑
                ┣ᕈᓄᒥ⊕ᓄᐱ◑
            ᔭ◑⊚ᐊ⊕┣ᒥ⋄ ◐╤╋ ≋ ┣◒⊖ᒧᒧ⊕ᐅ╋◖⊚⊖◐◗
            ⊚◑ᒧ∘⊖ᒥᒥ◑┫╪ᒥᒧ∘⊖╪╪◑ᓄᐊ◖ᐅ∷⋐⊚ᐱᓄ╧⋑∴⋐⊚⊖◐∘ᒧᒥ⊖ᒥᐱᒧ⋑∷ ⊞ ◖ᐅ∷◖⋐◐╤╋⋑◗∷ ⊕ᐅ ◐╤╋ ◑◒ᒧ◑ ∷∷◗◗
            ᒧ◑◒ᐅ∘ᒧᒥ⊖ᒥᒧ∘⊚◑┣ᕈ⊚ᐊ◖ᒧ⊕ᒥ◑⋄ ⊚ᐱᓄ╧⋄ ᔭ◑⊚ᐊ⊕┣ᒥ ≋≋ ∷ᕈ┳∷ ᕈ⊚ ◐╤╋ ≋≋ ∷ᓄᕈᒥ⋈ᐅᕈᐱᓄᐊ∷◗
            ⊕ᐅ ᔭ◑⊚ᐊ⊕┣ᒥ ≋≋ ∷ᕈ┳∷∴
                ⊚◑ᒧ∘ᕈ┳⋄ ⊚◑ᒧ∘⊚ᐱᓄ╧⋄ ⊚◑ᒧ∘⊚◑⊖ᒧᕈᓄ ≋ ᐟᒥ⊚ᐱ◑⋄ ⊚ᐱᓄ╧⋄ ∷∷
                ⊚◑ᒥᐱ⊚ᓄ ⊚◑ᒧ
            ⊚◑ᒧ∘⊚◑⊖ᒧᕈᓄ ≋ ◐╤╋
            ⊕ᐅ ᔭ◑⊚ᐊ⊕┣ᒥ ≋≋ ∷ᒥ◑⊚┫⊕ᓄ⊖◒∷∴
                ⊚◑ᒥᐱ⊚ᓄ ⊚◑ᒧ
        ⊚◑ᒥᐱ⊚ᓄ ⊚◑ᒧ


⌘ ⊖ ╪⊚◑ᒥ◑ᓄᐊ ◐◑⊘⋄ ᒧᕈ ᒥ╤◑ ᐊ◑┫ᕈ ⊚ᐱᓄᒧ ᕈᐅᐅ◒⊕ᓄ◑
ᐟᐟ╪⊖╧◑ ≋ ∷⊲╤ᒥ┫◒⊳⊲╪⊳∷ ⊞ ∷ᐟ⊚◑⊖◒ ◐ᕈ⊚ᐊᒧ ⊖⊘ᕈᐱᒥ ⊚◑⊖◒ ᒥ╤⊕ᓄ╧ᒧ∘ ∷ ⋆ ◵ ⊞ ∷⊲◿╪⊳⊲◿╤ᒥ┫◒⊳∷
ᐟᐟ◐⊖◒◒ ≋ ∷⊲╤ᒥ┫◒⊳⊲ᒥ⊕ᒥ◒◑⊳ᐟ╬ᐱᒧᒥ ⊖ ┫ᕈ┫◑ᓄᒥ∘∘∘⊲◿ᒥ⊕ᒥ◒◑⊳⊲◿╤ᒥ┫◒⊳∷
ᐟᐟ◐◑⊘ ≋ ⋐
    ∷⊖╪⊕∘◑⊗⊖┫╪◒◑∘ᕈ⊚╧∷∴ ⋐∷⊚ᕈᐱᒥ◑∷∴ ᐟ⊚⊖◐◖⊜◶◶⋄ ᐟᐟ╪⊖╧◑◗⋑⋄
    ∷ᓄ◑◐ᒧ∘◑⊗⊖┫╪◒◑∘┣ᕈ┫∷∴ ⋐∷╪◒⊖⊕ᓄ∷∴ ᐟ⊚⊖◐◖⊜◶◶⋄ ᐟᐟ╪⊖╧◑◗⋑⋄
    ∷ᒧ╤ᕈ╪∘◑⊗⊖┫╪◒◑∘┣ᕈ┫∷∴ ⋐∷╪◒⊖⊕ᓄ∷∴ ᐟ⊚⊖◐◖◷◶⊛⋄ ᐟᐟ◐⊖◒◒◗⋄ ∷⊕┫╪◑⊚ᒧᕈᓄ⊖ᒥ◑∷∴ ᐟ⊚⊖◐◖⊜◶◶⋄ ᐟᐟ╪⊖╧◑◗⋑⋄
    ∷╧ᕈᓄ◑∘◑⊗⊖┫╪◒◑∘ᓄ◑ᒥ∷∴ ⋐∷╪◒⊖⊕ᓄ∷∴ ᐟ⊚⊖◐◖◷◶◷⋄ ∷⊲╤ᒥ┫◒⊳ᓄᕈ ᒧᐱ┣╤ ╪⊖╧◑⊲◿╤ᒥ┫◒⊳∷◗⋑⋄
⋑


ᐊ◑ᐅ ⊚ᐱᓄ╧◖ᓄ⊖┫◑◗∴
    ᐊ◑ᐅ ╧◑ᒥ◖ᐱ⊚◒◗∴
        ╪⊖╧◑ᒧ ≋ ᐟᐟ◐◑⊘⊏ᐱ⊚◒∘ᒧ╪◒⊕ᒥ◖∷◿∷◗⊏⊜⊐⊐
        ⊕ᐅ ᓄ⊖┫◑ ≋≋ ∷⊚ᕈᐱᒥ◑∷∴
            ⊚◑ᒥᐱ⊚ᓄ ╪⊖╧◑ᒧ∘╧◑ᒥ◖∷⊚ᕈᐱᒥ◑∷◗
        ⊚◑ᒥᐱ⊚ᓄ ╪⊖╧◑ᒧ∘╧◑ᒥ◖ᓄ⊖┫◑◗ ᕈ⊚ ╪⊖╧◑ᒧ∘╧◑ᒥ◖∷╪◒⊖⊕ᓄ∷◗ ᕈ⊚ ᐟ⊚⊖◐◖◶⋄ ∷∷◗
    ⊚◑ᒥᐱ⊚ᓄ ╧◑ᒥ


⊕ᐅ ⋈⋈ᓄ⊖┫◑⋈⋈ ≋≋ ∷⋈⋈┫⊖⊕ᓄ⋈⋈∷∴
    ᓄᕈ◐ ≋ ⊏◶⊐
    ◒⊖ᐊᐊ◑⊚ ≋ ᐟᐅ◑ᒥ┣╤◑⊚◖⋐ᓄ⊖┫◑∴ ⊚ᐱᓄ╧◖ᓄ⊖┫◑◗ ᐅᕈ⊚ ᓄ⊖┫◑ ⊕ᓄ ᐟᐟ⊚ᐱᓄ╧ᒧ⋑⋄ ◒⊖┫⊘ᐊ⊖∴ ᓄᕈ◐⊏◶⊐◗
    ᒥ⊚⊕╪ᒧ ≋ ⊏∷⊖╪⊕∘◑⊗⊖┫╪◒◑∘ᕈ⊚╧∷⋄ ∷ᓄ◑◐ᒧ∘◑⊗⊖┫╪◒◑∘┣ᕈ┫∷⋄ ∷╧ᕈᓄ◑∘◑⊗⊖┫╪◒◑∘ᓄ◑ᒥ∷⊐ ⊞ ⊏∷ᒧ╤ᕈ╪∘◑⊗⊖┫╪◒◑∘┣ᕈ┫∷⊐ ⋆ ◕
    ᐅᕈ⊚ ᒥ⊚⊕╪⋄ ᒧ⊕ᒥ◑ ⊕ᓄ ◑ᓄᐱ┫◑⊚⊖ᒥ◑◖ᒥ⊚⊕╪ᒧ ⊞ ⊏∷ᒧ╤ᕈ╪∘◑⊗⊖┫╪◒◑∘┣ᕈ┫∷⊐◗∴
        ⊕ᐅ ᒥ⊚⊕╪ ≋≋ ◒◑ᓄ◖ᒥ⊚⊕╪ᒧ◗∴
            ᓄᕈ◐⊏◶⊐ ⊞≋ ᐟᐟ⊚◑ᒥ◑ᒧᒥ                    ⌘ ⊖ ᐊ⊖╋ ◒⊖ᒥ◑⊚ ᒥ╤◑ ╪◒⊖⊕ᓄ ⊚ᐱᓄ╧ ⊕ᒧ ⊚◑ᒥ◑ᒧᒥ◑ᐊ
        ⊚◑ᒧ ≋ ◒⊖ᐊᐊ◑⊚∘ᐅ◑ᒥ┣╤◖ᐅ∷╤ᒥᒥ╪ᒧ∴◿◿⋐ᒧ⊕ᒥ◑⋑◿╪⊖╧◑∷◗
        ╪⊚⊕ᓄᒥ◖ᐅ∷⋐ᒧ⊕ᒥ◑∴◌◴⋑ ⋐◖⊚◑ᒧ∘⊚ᐱᓄ╧ ᕈ⊚ ⊚◑ᒧ∘⊚◑⊖ᒧᕈᓄ◗∴◌⊜⋑ ∷ ⊞ ∷ ∷∘╬ᕈ⊕ᓄ◖⊚◑ᒧ∘⊖ᒥᒥ◑┫╪ᒥᒧ◗◗
```

## Hints

<details><summary>Hint 1</summary>

It's Python 3, standard library only. The first paragraph is the module's docstring.

</details>

<details><summary>Hint 2</summary>

One rune isn't a character at all. On its own it changes the letter after it; doubled, it changes the whole word.

</details>

<details><summary>Last resort</summary>

When you run the decoded program, the first line it prints is:

```
api.example.org    route        route:200
```

</details>

## Check your answer

The decoded file's SHA-256 is

```
e94648e6961dec4f1a44256618c10df5281a68f6e6f4ecd61f34360a5cae0872
```

so `sha256sum` tells you when every character is right, down to the last space.
