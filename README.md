# Absorb

A top-down 3D action game made with Unity. Fight your way through zombies and reach the potion to clear each of the 3 levels.

**[Download it for free on itch.io](https://erdemvontrier.itch.io/absorb)**

![Absorb gameplay](gameplay.gif)

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| Mouse | Aim |
| Left click (hold) | Shoot |
| `Shift` | Run |
| `Space` | Jump |
| `P` | Restart the level |

## How it works

- **Enemy AI:** Zombies move with NavMesh. They chase you when they see you, go to your last known position when they lose sight of you, and attack when they get close.
- **Levels:** Each level is a prefab that is created again on every restart.
- **Game flow:** `GameDirector` handles the menu, gameplay, win and lose states.

The game code is in `Assets/_project/Scripts`.

## Open in Unity

1. Install [Git LFS](https://git-lfs.com). The repo uses it for large files such as models and textures.
2. Clone the repo and open it with Unity **6000.3.9f1**.
3. Open `Assets/Scenes/MainScene` and press Play.

## Packages used

Universal Render Pipeline, AI Navigation, DOTween, SlimUI Modern Menu, Toon Soldiers, Shirtless Zombie Free, Free Quick Effects, FreeLabAssets

## License

My own code is licensed under [MPL 2.0](LICENSE). Third-party packages are covered by their own licenses.
