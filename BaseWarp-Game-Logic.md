**BaseWarp** is a DNA repair game that challenges players to restore a mutated complementary DNA strand by swapping its bases. This page explains the logic behind how the game operates, including the generation of strands, user interaction, and state management.

---

## Complementary Strand Generation

When a new game starts, the app randomly generates a **template DNA strand** of a specified length (default is 6):

```python
self.template_strand = self.generate_dna()
```

### Base-Pairing Rules

The correct complementary strand is computed using a dictionary of base-pairing rules:

```python
self.base_pairing = {"A": "T", "T": "A", "C": "G", "G": "C"}
self.correct_strand = [self.base_pairing[base] for base in self.template_strand]
```

For example:
- Template strand: `"ATGCTC"`
- Complementary strand: `["T", "A", "C", "G", "A", "G"]`

---

## Introducing Mutations

To simulate DNA damage, the correct complementary strand is shuffled:

```python
def introduce_mutations(self):
    mutated_seq = list(self.correct_strand)
    while True:
        random.shuffle(mutated_seq)
        if mutated_seq != self.correct_strand:
            break
    return mutated_seq
```

This ensures the mutated strand starts in an incorrect state. The player will need to restore it through swapping.

---

## State Management with Streamlit

To persist game state between interactions, the app uses `st.session_state`.

```python
if "dna_game" not in st.session_state:
    st.session_state.dna_game = DNAGame()
```

- `st.session_state.dna_game` holds the game instance.
- `st.session_state.game_over` tracks if the player has successfully completed the puzzle.
- Streamlit retains this data between reruns caused by button clicks.

---

## Interactive Base Swapping

The mutated strand is displayed as buttons. Players can click two buttons to swap their positions:

```python
cols = st.columns(game.length)
for i, col in enumerate(cols):
    with col:
        if st.button(game.mutated_strand[i], key=f"complementary-btn-{i}"):
            if game.selected is None:
                game.selected = i
            else:
                game.swap_bases(game.selected, i)
                game.selected = None
                st.rerun()
```

### Explanation:

- Each nucleotide is displayed as a button inside a column.
- When a button is clicked:
  - If it's the **first selection**, the index is stored (`game.selected = i`).
  - If it's the **second selection**, the game swaps the two selected bases using `swap_bases()`.
  - The interface is refreshed with `st.rerun()` to reflect the new strand state.

---

## Game Controls (Sidebar)

The sidebar contains controls to check the answer and restart the game:

```python
with st.sidebar:
    st.header("Game Controls")

    if st.button("Check Answer"):
        if game.check_answer():
            st.success("Correct! You repaired all mutations!")
            st.session_state.game_over = True
        else:
            st.error(f"Incorrect! Keep fixing mutations. Correct sequence: `{''.join(game.correct_strand)}`")

    if "game_over" in st.session_state and st.session_state.game_over:
        if st.button("Play Again!"):
            st.session_state.dna_game = DNAGame()
            st.session_state.game_over = False
            st.rerun()
```

### Explanation:

- **Check Answer**:
  - Compares the current `mutated_strand` with the `correct_strand`.
  - Displays success or error messages accordingly.
  - Sets `game_over = True` if correct.

- **Play Again**:
  - Resets the game by creating a new `DNAGame()` instance.
  - Resets the `game_over` flag.
  - Refreshes the app with `st.rerun()`.

---

## Summary of Logic Flow

1. A random DNA strand is generated.
2. Its correct complement is built.
3. The complement is shuffled to introduce mutations.
4. The player swaps bases using on-screen buttons.
5. The answer is checked using dictionary logic.
6. A correct result ends the game; otherwise, the player continues.
7. The game can be restarted using the sidebar.

This interaction loop teaches the concept of base-pairing and allows users to explore DNA repair through interactive logic and stateful UI.
