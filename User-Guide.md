[🇩🇪 Deutsch](Benutzeranleitung) · 🇬🇧 English

# SortForge – User Guide

SortForge builds programs for the **Logic Sorter** in Stationeers and exports them as IC10 code. Instead of shifting bits by hand, you put the filters together in a list and copy the finished code onto your IC chip.

**Open it in your browser:** https://ghardo.github.io/stationeers-sort-forge/

No installation or account needed. Your settings and instructions are saved in the browser automatically and are still there on your next visit.

---

## Contents

1. [Quick start](#quick-start)
2. [The interface at a glance](#the-interface-at-a-glance)
3. [Settings](#settings)
4. [Adding and editing instructions](#adding-and-editing-instructions)
5. [Instruction types](#instruction-types)
6. [The mode: All, Any, None](#the-mode-all-any-none)
7. [The IC10 output](#the-ic10-output)
8. [Importing existing code](#importing-existing-code)
9. [Using the code in game](#using-the-code-in-game)
10. [Examples](#examples)
11. [Limits and warnings](#limits-and-warnings)
12. [FAQ](#faq)

---

## Quick start

1. Open SortForge and pick your language in the top right (**DE** / **EN**).
2. Under **Device**, select the port your Logic Sorter is connected to (e.g. `d0`).
3. Pick the **mode** (default: `1 Any`).
4. Add instructions with the **+ Prefab**, **+ Sorting class**, **+ Slot type**, **+ Quantity** or **+ Limit** buttons and fill in the fields.
5. Click **Copy** in the IC10 panel on the right.
6. In game, paste the code into the IC editor, save it to the chip and let the chip run once.

Items that match the filters go to the sorter's **second output**, everything else to the **first**.

---

## The interface at a glance

The page has two areas (stacked on narrow screens):

| Area | Contents |
| --- | --- |
| **Left: editor** | Settings bar, add buttons, the list of instructions |
| **Right: IC10** | The generated code, counters for lines and sorter slots, warnings and the **Copy** button |

The header also has a link to the source code on GitHub and the language switch.

Wherever you see a small **ⓘ**, hover over it (or tap it) for a short explanation. The add buttons have tooltips too.

---

## Settings

The settings bar sits above the instruction list.

### Device

The IC housing port the Logic Sorter is connected to: `d0` to `d5`. `db` is the device the chip itself is inserted into.

### Clear memory (clr)

Adds `clr <device>` at the start. This wipes the sorter's whole memory before the new instructions are written.
**Recommended** – otherwise old instructions can remain after the new ones if the new program is shorter than the old one.

### Set mode

Adds `s <device> Mode <value>`. The dropdown next to it sets how the filters are combined (see [The mode](#the-mode-all-any-none)). When unchecked, the sorter keeps whatever mode it already has.

### Register

The scratch register (`r0` to `r15`) used to build each instruction before it is written to the sorter with `put`. Pick one the rest of your script does not use.
With the `sll / or` code style, a second dropdown appears for an extra register.
Compact mode needs no registers, so the field is greyed out there.

### Code style

Just notation – the result in the sorter is identical either way.

- **ins (insert bit field)** – shorter, needs only one register. Default.
- **sll / or** – the classic shift-and-or variant, needs a second register.

### Compact (precomputed numbers)

Precomputes every instruction as a ready-made number, so each instruction takes only **one** line (`put d0 0 589827`). Ideal when the code would otherwise be too long for one chip, but less readable.
For prefab filters, the prefab name is added as a comment at the end of the line, so the code stays readable and can be imported again later.

> Note: if a **slot type** contains a name SortForge doesn't know, the number can't be precomputed. That one instruction is then written in the normal style and the game resolves the value.

### Comments

Adds a plain-text comment line before every instruction, e.g. `# 0: SortingClass = Ores`. Handy for reading the code later, but costs one extra line per instruction.

---

## Adding and editing instructions

### Adding

Use the buttons in the toolbar:

| Button | Adds |
| --- | --- |
| **+ Prefab** | Prefab equals |
| **+ Sorting class** | Compare sorting class |
| **+ Slot type** | Compare slot type |
| **+ Quantity** | Compare quantity |
| **+ Limit** | Limit next instruction |

New instructions are always added at the end of the list. You can change the type of an existing instruction at any time with the dropdown in its row – that dropdown also offers **Prefab not equals**.

### Anatomy of a row

Each row in the list contains:

1. **Number** – the memory slot in the sorter (starts at 0).
2. **Type** – dropdown with an ⓘ explanation.
3. **Fields** – depending on the type: prefab name, condition, sorting class, slot type or a number.
4. **Result value** – the final 64-bit number written to the sorter (hover to see it in hex). If the instruction is invalid, the error message is shown here in red instead.
5. **Actions**:
   - **▲ / ▼** – move up / down
   - **⧉** – duplicate (the copy appears right below)
   - **✕** – remove

### Clear all

**Clear all** on the right of the toolbar removes all instructions after asking for confirmation. Your settings are kept.

### Order

The order in the list is the order in the sorter's memory. It matters most for **Limit** instructions, because they always apply to the instruction directly after them.

---

## Instruction types

### Prefab equals / Prefab not equals

Matches exactly one item type (or, for *not equals*, every item except that one).

- Enter the **prefab name**, e.g. `ItemIronOre` or `ItemSteelIngot`. The computed hash is shown next to it (`#…`).
- Alternatively, enter the **hash as a number** directly.
- The name must not contain spaces or quotes.

In the code the name appears as `HASH("ItemSteelIngot")`; the game converts it itself.

> Tip: you can look up an item's prefab name in the in-game Stationpedia.

### Compare sorting class

Filters by item category. Pick a **condition** and a **sorting class**:

`Default`, `Kits`, `Tools`, `Resources`, `Food`, `Clothing`, `Appliances`, `Atmospherics`, `Storage`, `Ores`, `Ices`

### Compare slot type

Filters by the slot type an item fits into. This is a free text field. Allowed are:

- a name with prefix, e.g. `SlotClass.Ore`, `SlotClass.Battery`, `SlotClass.Ingot`
- a name without prefix, e.g. `Ore`
- a plain number

SortForge computes known names itself. For unknown names, the result value shows "Value is resolved in game" – the code still works as long as the game knows the name.

### Compare quantity

Filters by stack size. Pick a condition and a number from `0` to `65535`, e.g. `> 10` for stacks with more than 10 items.

### Limit next instruction

Limits the instruction **directly after it**: that instruction only applies to the given number of items (`0` to `2147483647`). Make sure the limit sits right before the instruction it is meant to limit.

### Conditions

Sorting class, slot type and quantity take a condition:

| Shown as | Meaning |
| --- | --- |
| `= Equals` | equal to |
| `> Greater` | greater than |
| `< Less` | less than |
| `≠ NotEquals` | not equal to |

---

## The mode: All, Any, None

The mode defines how the filters together decide whether an item is a **match**:

| Value | Mode | An item matches if … |
| --- | --- | --- |
| `0` | **All** | **every** filter matches |
| `1` | **Any** | **at least one** filter matches |
| `2` | **None** | **no** filter matches |

Matches go to the sorter's **second** output, everything else to the **first**.

Rules of thumb:

- Sort out **several items** (iron ore *or* copper ore *or* …) → **Any**
- An item has to meet **several conditions at once** (e.g. ore *and* stack > 10) → **All**
- Sort out everything **except** certain items → **None**

---

## The IC10 output

The right-hand panel shows the finished code and updates on every change.

- **Line counter** (`n / 128 lines`) – turns red when the code no longer fits on one chip.
- **Slot counter** (`n / 32 slots`) – turns red when you have more instructions than the sorter can store.
- **Warnings** – shown in red below the header (see [Limits and warnings](#limits-and-warnings)).
- **Copy** – copies the code to the clipboard. The button is disabled while any instruction is invalid.

Example (style `ins`, mode Any, sorting class = Ores and prefab = ItemSteelIngot):

```
clr d0
s d0 Mode 1
move r0 SorterInstruction.FilterSortingClassCompare
ins r0 Equals 8 8
ins r0 SortingClass.Ores 16 16
put d0 0 r0
move r0 SorterInstruction.FilterPrefabHashEquals
ins r0 HASH("ItemSteelIngot") 8 32
put d0 1 r0
```

The same in compact mode with comments:

```
clr d0
s d0 Mode 1
# 0: SortingClass = Ores
put d0 0 589827
# 1: Prefab = ItemSteelIngot
put d0 1 931885190401 # ItemSteelIngot
```

---

## Importing existing code

Already have sorter code – your own, from a forum or from SortForge? Load it back into the list:

1. Click **Import IC10**.
2. Paste the code into the text box.
3. Click **Apply**.

What happens:

- Every `put` instruction is evaluated and loaded into the list (sorted by memory slot).
- All three styles are recognised (`ins`, `sll / or`, compact numbers), plus `define`, `alias`, `move`, `add`, `sub`, `and`, `or`, `xor`, `sll`, `HASH("…")`, hex (`$FF`) and binary (`%1010`) numbers.
- **Device**, **Clear memory** and **Mode** are taken from `clr` and `s … Mode …`.
- Prefab names are restored if they appear as `HASH("…")` or as a comment on the line. Otherwise the hash is shown as a number.
- If the list already has instructions, you are asked whether to replace them.

Lines that have nothing to do with the sorter (e.g. `yield`, `j`, labels) are skipped. For these and for unknown values, the dialog shows **warnings** with line numbers. The import is still applied, but the dialog stays open so you can read the warnings – then close it with **Close**.

---

## Using the code in game

1. Connect the **Logic Sorter** and an **IC Housing** to the same data network.
2. Set the IC housing port (e.g. `d0`) to the sorter – it has to match the **Device** setting in SortForge.
3. Insert an IC10 chip, open the editor (e.g. on a computer with an IC Editor motherboard), paste the copied code and export it to the chip.
4. Power on the housing. The code runs once and writes the instructions into the sorter.

The code has no loop – it only needs to run once. The instructions then stay stored in the sorter. You can reuse the chip afterwards or embed the code in a larger script (pick a free register in that case).

---

## Examples

### Sort out all ores

| Setting | Value |
| --- | --- |
| Mode | `1 Any` |
| Instruction 0 | Compare sorting class: `= Equals` `Ores` |

Ores → second output, everything else → first output.

### Sort out several specific items

| Setting | Value |
| --- | --- |
| Mode | `1 Any` |
| Instruction 0 | Prefab equals: `ItemIronOre` |
| Instruction 1 | Prefab equals: `ItemCopperOre` |
| Instruction 2 | Prefab equals: `ItemGoldOre` |

### Sort out only larger ore stacks

| Setting | Value |
| --- | --- |
| Mode | `0 All` |
| Instruction 0 | Compare sorting class: `= Equals` `Ores` |
| Instruction 1 | Compare quantity: `> Greater` `10` |

Only items that are ore **and** have a stack of more than 10 go to the second output.

### Sort out everything except ice

| Setting | Value |
| --- | --- |
| Mode | `2 None` |
| Instruction 0 | Compare sorting class: `= Equals` `Ices` |

Everything that is **not** ice goes to the second output.

---

## Limits and warnings

| Warning | Cause | Fix |
| --- | --- | --- |
| *n invalid instruction(s)* | A required field is empty or invalid (the row has a red border). | Read the message in the row and fix the field. |
| *Too many lines for one chip* | More than **128 lines**. | Enable **Compact**, turn off **Comments**, or split across several chips. |
| *n line(s) longer than 90 characters* | IC10 allows at most **90 characters** per line. | Usually a very long prefab name – enter the hash as a number instead. |
| *The sorter only has 32 memory slots* | More than **32 instructions**. | Combine instructions, e.g. use a sorting class instead of many single prefabs. |

Possible error messages inside a row:

- *Prefab name missing* / *Prefab name must not contain spaces/quotes*
- *Slot type missing* / *Slot type must not contain spaces*
- *Value must be between … and …* (quantity or limit out of range)

---

## FAQ

**Is my data uploaded anywhere?**
No. SortForge runs entirely in your browser. Settings, instructions and language are only kept in your browser's local storage.

**How do I start over?**
**Clear all** removes all instructions. Settings stay until you change them.

**Can I move my setup to another computer?**
Copy the code and load it on the other machine with **Import IC10**.

**What's the difference between `ins` and `sll / or`?**
Only the notation. Both write exactly the same values into the sorter. `ins` is shorter and needs only one register.

**What are the numbers on the right of each row?**
The final 64-bit value the instruction writes to the sorter – the same number that appears in compact mode. Hover over it to see it in hex.

**Where can I find the technical details of the bit layout?**
In the [project README](https://github.com/Ghardo/stationeers-sort-forge#instruction-layout) and the [Stationeers Community Wiki – Logic Sorter](https://stationeers-wiki.com/Logic_Sorter).

**I found a bug / have a feature request.**
Please open an issue on [GitHub](https://github.com/Ghardo/stationeers-sort-forge/issues).
