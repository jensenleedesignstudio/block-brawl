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