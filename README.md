
# How a Speaker Turns Electricity into Sound?

It is a interactive webpage that explains how a speaker turns electrical signals into sound waves you can hear. Instead of just reading text, paragraphs, you can interact with sliders, flip currents, play real sound from your device, and see inside a speaker step by step.


## What You Can Explore
- **Basic Parts** - A look at the permanent magnet, voice coil, and cone.
- **Volume and Wave Amplitude** - volume and speed sliders to see how cone moves and changes wave height and frequency.
- **Electromagnetism & Voice Coil** - Push and pull the cone with `+` and `-` current, or turn on AC current to make it vibrate back and front.
- **Real Sound Generator** - Using the browser's Web Audio API so you can actually hear pitch (80 Hz to 800 Hz), volume, and Sine/Square/Triangle wave shapes on your own device speaker.
- **Why Speakers Need a Box** - Toggle between an open speaker and a closed box to check how trapping the back wave stops bass cancellation.
- **Woofer vs. Tweeter (2-Way Crossover)** - Compare a large woofer, a small tweeter, and a 2-way setup with a crossover split slider (300 Hz to 3500 Hz) to check what happens when the split is too high or too low in speaker.
- **Air Particles(Compression & Rarefaction)** - Track one specific air particle in slow motion to see that air doesn't blow across the room like a fan, it only just vibrates in place.
- **Stepwise Summary & Quick Quiz** - A recap of the whole chain from audio signal to your ear, with a 4-question quiz to test what you understood.


## Built With
- HTML5
- CSS3
- Vanilla JavaScript (no frameworks)
- Web Audio API (for the real sound generator)
- Inline SVG (for the woofer/tweeter and air particle demos)


## Files

- `index.html` - All main functions, SVG visuals, and JavaScript logic
- `style.css` - Styling and layout
- `README.md` - Basic project overview


## How to Run Locally
1. Clone or download this repository.
2. Open `index.html` in a web browser.
3. Make sure to keep the style css file in the same folder as index.html

## Live Demo

https://s4rthak-m.github.io/How-does-a-speaker-works-/
