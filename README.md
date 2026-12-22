# EZ Plinko

A Plinko game in one Python file, built with `tkinter`, for playing around with or learning how simple 2D physics works. It uses play money only.

[![License](https://img.shields.io/github/license/kubaam/ez-plinko-python)](LICENSE)
[![Stars](https://img.shields.io/github/stars/kubaam/ez-plinko-python)](https://github.com/kubaam/ez-plinko-python/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/kubaam/ez-plinko-python)](https://github.com/kubaam/ez-plinko-python/commits/main)

## Quick start

You need Python 3 with `tkinter` (included in the python.org installers; on Debian/Ubuntu run `sudo apt-get install python3-tk`). There are no packages to install.

```bash
git clone https://github.com/kubaam/ez-plinko-python.git
cd ez-plinko-python
python main.py
```

## How to play

1. Enter a **Starting Balance** and click **Start Game**.
2. Optional: change the **Ball Price** and click **Update Price**. The default is 1.00.
3. Click **Drop Ball**. Each ball costs the ball price, and you can drop several at once.
4. When a ball lands, you get the ball price times the slot's multiplier.

**Pause** freezes the balls. **Reset / New Game** clears the board and the balance.

Default slots, left to right:

```text
x3  x2  x1  x0.5  x0.25  x0.1  x0.1  x0.25  x0.5  x1  x2  x3
```

## Features

- Several balls in play at the same time
- Gravity, peg bounces, wall bounces and a small random sideways drift
- A 10-row peg pyramid and 12 reward slots
- Pegs re-center and slots stretch when you resize the window
- About 340 lines of code with no dependencies

## Customize it

Edit these values at the top of `PlinkoGameMultiBalls.__init__` in `main.py`:

| Setting | Default | What it changes |
| --- | --- | --- |
| `rows` | `10` | Rows of pegs |
| `rewards` | 12 values, see above | Slot multipliers; the number of values sets the number of slots |
| `ball_radius` | `12` | Ball size in pixels |
| `obstacle_radius` | `4` | Peg size in pixels |
| `obstacle_spacing` | `60` | Horizontal distance between pegs |
| `row_height` | `50` | Vertical distance between rows |
| `gravity` | `0.25` | Speed added to a falling ball each frame |
| `default_ball_price` | `1.0` | Ball price at start and after a reset |

Colors are the `bg`, `fg`, `fill` and `outline` values in the widget and drawing methods.

## How it works

Tkinter's `after()` calls `_update_balls()` about every 20 ms. Each call adds gravity and random drift, moves every ball, pushes balls out of pegs they overlap, and pays out when a ball passes the last row. There are no threads.

The result comes from this simulation. No odds are set in advance, and changing the pegs, gravity or slots changes them.

## Known issues

- The payout uses the ball price at landing time. Changing the price while a ball is falling changes its payout.
- Balance and ball price accept any number, including negative ones.
- After a reset while paused, the pause button still says **Resume**, although the game is not paused.
- The peg spacing does not scale with the window.
- The balance is not saved when you close the game.

## Contributing

[Issues](https://github.com/kubaam/ez-plinko-python/issues) and pull requests are welcome.

If you like the project, you can support it through [PayPal](https://paypal.me/JakubAmbrus).

## License

[MIT](LICENSE)
