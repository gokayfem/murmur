# Murmur

A swarm of lights that lives on a web page. It senses one thing about you, where your pointer is and how it moves, and decides for itself what to do about it. There are no buttons and nothing to click.

## What it does

- Most of the time it minds its own business: drifting, exploring the screen, playing, resting.
- When your pointer does something it finds interesting, it may turn toward you, come over, follow, or circle the pointer.
- It tires of company and wanders off. It tires of a movement it has seen before.
- A new one is wary. Staying near it gently earns its trust over a few minutes. Scribbling the pointer over it frightens it and costs trust.
- When two wishes are close, it splits into lobes and you can watch one win.
- It sleeps at night when nobody is there.

One being lives in each browser. It is saved in `localStorage`, so it remembers you between visits. Clearing the site's data starts a new one.

## How it decides

Everything runs in the page. There is no server and no AI model behind it.

It keeps a few needs (energy, company, novelty, safety, how crowded it feels), a mood, a temperament fixed at birth, a level of trust in you, and a coarse map of the screen. Every second or two it scores about seventeen things it could do against that state, with some randomness, and picks. What happened last time it chose something shifts the score next time.

Add `#mind` to the address, or press `M`, to see a small readout of its state and what it last weighed.

## Running it

It is a single file. Open `index.html` in a browser, or serve the folder with any static host.

For GitHub Pages: Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.

## Citation

If you use this repository in your work, please cite it using the BibTeX below or the [citation metadata](CITATION.cff). Please also cite any third-party work you use.

Repository maintained by [Gökay Aydoğan](https://www.researchgate.net/profile/Goekay-Aydogan-2) at [fal.ai](https://fal.ai) ([ORCID](https://orcid.org/0000-0002-2343-9433) · [gokay@fal.ai](mailto:gokay@fal.ai)).

<details>
<summary>📚 <i>BibTeX</i></summary>

```bibtex
@misc{aydogan2026murmur,
  author       = {Gökay Aydoğan},
  title        = {{Murmur}},
  year         = {2026},
  howpublished = {\url{https://github.com/gokayfem/murmur}},
  note         = {GitHub repository, fal.ai},
  url          = {https://github.com/gokayfem/murmur}
}
```

</details>
