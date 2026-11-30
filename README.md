# block brawl 🥊

> step into the ring and throw a punch wth your webcam or keyboard

https://github.com/jensenleedesignstudio/block-brawl/issues/1#issue-6702942693

[play block brawl live →](https://block-brawl-ecru.vercel.app/)

--- 

## ✨ features

| features | what you can do | 
| --- | --- |
| 📷 motion controls | throw a jab, bring both hands up to block, shift your shoulders to slip a punch |
| ⌨️ keyboard controls | use J for a jab, K for a cross, and L for a hook. hold space to guard | 
| 🥊 solo boxing | face against a trained opponent using reinforcement learning | 
| 🎮 online matches | create a party, share the code, and ready up for a match | 

## how it works

1. **movement → boxing input** — after you calibrate your stance, MediaPipe tracks your joints in the browser. extending your arm quickly triggers a punch. bringing it back to guard gets that hand ready for the next one.
2. **input → fight** — the combat engine checks timing, range, and guard on each hit. raise your guard just before impact for a perfect block that briefly dazes your opponent.
3. **opponent → response** — in solo mode, a Python service runs the trained boxing policy. in online matches, a Socket.IO server resolves both players’ moves and sends the fight state to their browsers.

## 🚀 local setup

you’ll need Git, Node.js 22.12 or newer, and npm.

### 1. clone the game

```bash
git clone https://github.com/jensenleedesignstudio/block-brawl.git
cd block-brawl
```

### 2. start the game and multiplayer server 

``` bash 
npm ci
npm run dev
```

open [the local game](http://localhost:5173). to try multiplayer on one computer, open it in two tabs, choose **Online** and keyboard controls in each, then create a party in one tab and join from the other.

### 3. choose your controls and opponents

for webcam play, select **Motion controls**, allow camera access, and stand far enough back for both wrists, elbows, shoulders, and hips to fit in the frame. hold a relaxed guard while the game calibrates.

for **VS CPU**, set up the Python environment and compatible checkpoint using the [opponent setup guide](training/README.md). run `npm run ml:serve` in a second terminal and wait for the game to show the opponent is connected.

## 🧪 testing

from the project root, run the regression suite for combat, gesture detection, online parties, and more: 

```bash
npm test 
```

to run lint, unused-code checks, the production build, and the regression suite together: 

```bash
npm run verify 
```

[release checks and known limits](docs/release-readiness.md) · [online party setup](docs/online-parties.md) · [deploy the trained opponent](docs/deploy-ai-render.md)