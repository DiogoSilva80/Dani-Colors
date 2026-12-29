# Dani's colors
 
A color-mixing game I built for my girlfriend, with 1000 levels, that runs in the browser. Drag paint onto a white board, stir it with your mouse or finger, and try to match the target color.
 
**[Play it here](https://diogosilva80.github.io/Dani-Colors/)**, on a phone or a computer. There is nothing to install and no account to create. The game's interface is in Portuguese.
 
## How to play
 
1. Look at the target color in the top corner.
2. Drag blue, yellow, red, white or black from the palette onto the board. Use ×1, ×2 or ×4 to choose how many drops each blob adds, up to 20 on the board.
3. Press on the board and move to stir. Colors only blend where you mix them.
4. When you think it matches, press **Avaliar** (Evaluate) to see your score.
 
You pass a level with a score above 90%. If you miss, the game tells you what is off, such as "too light" or "still streaky", and you can keep working on the same paint.
 
| Score | Stars |
|---|---|
| 91% or more | 1 |
| 95% or more | 2 |
| 98% or more | 3 |
 
Each hint (**Dica**) reveals how much of one color the exact recipe uses, and costs one star. You always keep at least one star for passing.
 
## Levels
 
- Every target needs at least three colors, and the recipes get longer as you go.
- Levels come in 20 boxes of 50. The first level of each box is always open, and passing a level opens the next one.
- The level map fills in with the color of each level you pass.
 
## Keyboard shortcuts
 
| Key | Action |
|---|---|
| `1` to `5` | Add blue, yellow, red, white or black |
| `M` | Stir |
| `A` | Evaluate |
| `Backspace` | Undo |
 
## Run it locally
 
Download `index.html` and open it in a browser. The whole game is in that one file, with no dependencies and no build step. The only thing it loads from the internet is a font from Google Fonts, and it still works without it.
 
## How it works
 
- **Paint:** the board is a grid of cells, and each cell stores how much of the five colors it holds. Stirring pushes paint along with the brush and blends what is underneath, drawn on an HTML canvas.
- **Mixing:** colors combine like paint rather than light, so blue and yellow make green.
- **Scoring:** the score measures the distance between your color and the target in OKLab, a color space designed to follow human vision. Unmixed streaks lower it.
- **Progress:** saved in the browser's local storage. It stays on that device and is lost if you clear the site's data.
 
