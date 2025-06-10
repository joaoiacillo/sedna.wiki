The `Game` is the root that connects all parts of your
story — characters, scenes, renderers, and so on.

You can create a game by calling `sedna.game()`.

```js
const game = sedna.game();
```

By default, every new game uses `document.body` as the
main container. Sometimes, this is all you might need,
but you are able to change the element that the game
_renders_ upon:

```js
const container = document.getElementById("game");
const game = sedna.game({ renderer: { container } });
```

From now on, the game will render itself inside the
element targeted by `#game`.