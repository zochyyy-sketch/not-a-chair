# Not a Chair

A small game for the browser. In a robot waiting room, chairs are forbidden. Offer the last robot something else. If it holds him, it was a chair, and the manager, a hen, takes it away.

- Pick a thing from the shelf, tip it onto another side if you like, and let him sit. Mouse, finger or keyboard, each works alone.
- If you do nothing, the story runs by itself to the end, in about two minutes.
- After the story you can try all 33 things.

Open `index.html` through a web server, or turn on GitHub Pages for this folder. All paths are relative and nothing is loaded from other sites.

## What is AI and what is not

- All 35 things and animals, also the hen and the chick, were generated with **Hyper3D Rodin** (Gen-2.5, High). 25 come from written requests, 8 from pictures drawn by our own program, and 2 were cut from the wedding cake with BANG to Parts.
- Nobody wrote down which things hold the robot. A physics simulation in your browser decides every try. The shape of the model and the side it stands on make the difference. We set the weight and one measure of each thing.
- Sitting down was trained: one very small network with 44 numbers, the same in every robot. It comes from an earlier work of ours, Nobody Has a Chair. It works in this simulation only.
- The hook, the stamp, the hen, the chick, the faces and the walking are animation.
- The robots, the room, the code, the texts and the sounds were made with **Claude Code**, an AI by Anthropic. The sounds are made in your browser. There is no recorded sound.
- While you play, nothing is sent to an AI service.

Entered by Ladislav Palocsányi, Slovakia. He set the goal and gave a free hand.

## Licences

See `licenses/README.txt`.
