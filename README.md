# Twin Lanterns — A Painterly Spot-the-Difference

Two watercolor paintings, almost the same… find every difference.

Twelve hand-painted-style scenes (snowmelt lake town, a city in the clouds,
floating isles, a harbour at dusk, a sakura river town, a desert oasis,
a lighthouse cove, a waterfall village, a maple bridge town, a snowy
hot-spring village, a windmill meadow and a canyon river town), each with 12 hidden
differences worked into the painting itself — a roof re-tinted, a house or isle quietly erased, a cloned bush or cloud, a window gone dark, two distant birds, a cat in shadow, one small
windows, blossoms and more, painted into the second picture.

## How to play
- Open `game/index.html` in a desktop browser (works fully offline, one file).
- Pick a painting and a difficulty (Gentle / Breezy / Stormy).
- Click either painting where they differ. Wrong clicks cost time.
- H = hint. The pink heart Rescue button (J) circles one unfound
  difference on both paintings for 3 seconds — tap it yourself to claim it.
  Rescue costs 20 seconds and 100 points, up to 3 times per painting;
  it glows when only one difference remains.
- Gentle generative piano + wind-chime background music (WebAudio,
  starts on first tap, low volume). Music button top-right or M = mute;
  the choice is remembered.
- P = pause, Tab switches paintings,
  arrow keys + Space play by keyboard. Touch works too.
- Finish fast for three stars; stars are saved between visits.
  Winning flies the stars in under falling cherry-blossom petals.

## Tech
Single self-contained HTML file (~951 KB): scene artwork embedded as
compressed WebP, differences drawn on canvas with soft painterly shading,
WebAudio chimes, glass-and-gold gallery UI with SVG icons, no network requests, no dependencies.
