# Gems Seeker: educational game built on a binary search tree

[Español](README.md) · **English**

<p align="center">
  <img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/gems-seeker-game-en.svg" width="100%" alt="Gems Seeker, educational game"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python%203-0601AB?style=for-the-badge" alt="Python 3"/>
  <img src="https://img.shields.io/badge/Pygame-2044FA?style=for-the-badge" alt="Pygame"/>
  <a href="docs/Gems%20Seeker.pdf"><img src="https://img.shields.io/badge/Project%20document-776EFE?style=for-the-badge" alt="Project document"/></a>
</p>

2D adventure for school-age children: a miner's pickaxe explores the forest, collects gems, opens chests and looks for the exit portal while dodging enemies.

There is a data structure underneath: the inventory is a **binary search tree (BST) written from scratch**, sorted by the power of each gem. Almost everything that happens in a match is an operation on that tree.

*The game and the project document are in Spanish.*

<p align="center">
  <img src="docs/captura-juego.png" width="80%" alt="Gems Seeker match with gems, chests, an enemy and the portal"/>
</p>

## How to play

1. **Collect gems.** Each one has a number: its power.
2. **Open every chest.** Each chest asks for a power; if you don't have that gem, the closest one is used.
3. **Watch out for enemies.** If they catch you, they take a gem.
4. **Cross the portal.** It consumes your most powerful gem.

| Key | Action |
|---|---|
| `W` `A` `S` `D` or arrows | Move |
| `Space` | Surprise event: trap, special gem or search |
| `I` / `P` / `O` | Show the inventory in in-order, pre-order or post-order |
| `R` | Start over with a new map |

## The tree inside the game

| BST operation | In the match |
|---|---|
| Insertion | Collecting a gem |
| Search | Checking whether you have the gem a chest asks for |
| Deletion | Spending a gem or losing it to a trap |
| Successor and predecessor | Choosing which gem the enemy takes if you lack the one it asks for |
| Maximum | Paying to cross the portal |
| Traversals | Showing the inventory |

## Run it

Python 3 is required.

```bash
git clone https://github.com/Nataly-Cardenas/gems-seeker-game.git
cd gems-seeker-game
pip install -r requirements.txt
python main.py
```

## Structure

```
main.py          Screens, controls and main loop
core/            Binary search tree and node
game/            World, player, gems, chests, enemies and portal
assets/sprites/  Game images
docs/            Project document and screenshots
```

## Authors

- **Katherin Barrera** · [GitHub](https://github.com/KathBarrera)
- **Nátaly Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)
- **Valeria Florez** · [GitHub](https://github.com/valeriaflorezs)
- **Laura Rivera** · [GitHub](https://github.com/lauraformore)

Universidad del Norte. Course: Data Structures 2, 2025. Original repository: [valeriaflorezs/Gems_seeker](https://github.com/valeriaflorezs/Gems_seeker).
