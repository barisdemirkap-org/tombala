# Tombala

A 1-90 tombala (bingo) caller in one file, `index.html`. No install, works offline on one device.

- Type the drawn number and press Enter, or tap it on the board.
- **Büyük ekran** opens a second window for the TV or projector; it follows the first one. Click it for full screen.
- **Geri al** removes the last number. **Yeni oyun** clears the game after a second press.
- The game is kept in the browser if the page is closed.

## Live on other devices

The page shows a 6-digit code. On another device open the shared link (**Paylaş**), or type the code in the box and press
**Kodla izle**. That device only shows the game. The numbers travel encrypted (key made from the code) through the public
MQTT servers of EMQX and HiveMQ; nobody guarantees those servers. Someone who guesses the code can see the game.
