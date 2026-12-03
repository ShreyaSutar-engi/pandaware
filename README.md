# PandaWare

An open-source, EMG-controlled prosthetic hand. Affordable, understandable, and yours to change.

**Docs:** https://shreyasutar-engi.github.io/pandaware/

## What's here

```
.
├── web/        The docs site (plain HTML and CSS, no build step)
├── cad/
│   ├── step/   STEP files for every part, for editing in any CAD program
│   └── stl/    STL files for printing
├── .github/workflows/deploy.yml   Publishes web/ to GitHub Pages on every push to main
├── LICENSE         MIT, for firmware and other code
└── LICENSE-DOCS.md CC BY 4.0, for docs and hardware designs
```

The Onshape source documents are public:

- [Fingers](https://cad.onshape.com/documents/b450171475574582684c4799/w/47c66a47570dffaa651a1c7d/e/b9e216c0da2b00b43451ac80)
- [Hand, thumb and forearm](https://cad.onshape.com/documents/01846624b9cea47c0def8825/w/19642d9b3fb19bd6c92f9745/e/b12947016f13ac444aeb0029)

## Print settings

PETG, 40% infill, every part printed facing up (fingers base-down). Heat-set inserts go in the five pockets on top of the palm and in the forearm's board mounting holes.

## Editing the site

Open any file in `web/` in a browser, or run a local server:

```bash
cd web
python -m http.server 8000
```

Then go to http://localhost:8000. Push to `main` and the site updates on its own.

## License

- Documentation and hardware designs (`web/`, `cad/`): [CC BY 4.0](LICENSE-DOCS.md). Share and adapt freely, with credit to PandaWare.
- Firmware and other source code: [MIT](LICENSE).
