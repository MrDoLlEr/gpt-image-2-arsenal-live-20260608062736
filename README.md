# GPT Image 2 Arsenal

A dark, bilingual (Arabic / English) prompt gallery and API playground for **GPT Image 2**.
Browse curated prompts with their output images, filter by category, copy a prompt in one click, and send it straight to the image API from the browser.

Built by a multimedia designer for designers, art directors, and prompt engineers who want a fast visual reference instead of scrolling long markdown lists.

## Features

- **Gallery** of 50+ curated prompt and output pairs across 7 categories: Posters, UI, Portraits, E-commerce, Ads, Characters, Comparisons
- **Category filters** with colour-coded tags and a detail view for each prompt
- **One-click copy** of the full prompt
- **Try** panel to send a prompt to the image generation API from the page
- **API** section with ready-to-paste `curl` examples
- Single static `index.html`: no build step, no dependencies, works on GitHub Pages
- Arabic-friendly typography (Cairo) with Archivo Black and IBM Plex Mono

## Quick start

```bash
git clone https://github.com/MrDoLlEr/gpt-image-2-arsenal.git
cd gpt-image-2-arsenal
open index.html   # or: python3 -m http.server 8000
```

Or use it live on GitHub Pages.

## Using the API playground

The Try panel and the `curl` examples expect your own API key. Never commit your key to the repo.

```bash
curl https://api.evolink.ai/v1/images/generations \
  -H "Authorization: Bearer $EVOLINK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-image-2","prompt":"your prompt here"}'
```

## Project structure

```
index.html   the whole app: gallery data, UI, API playground
DESIGN.md    design tokens (colours, type, radius, spacing)
```

## Roadmap

- Split prompt data into a `prompts.json` file so contributors can add prompts without touching the UI
- Search across prompts
- Support for the OpenAI Images API endpoint alongside EvoLink
- Arabic prompt translations
- Favourites saved locally

## Contributing

Pull requests are welcome. To add a prompt, open a PR with the prompt text, its category, and an output image you have the rights to share. For bigger changes, open an issue first.

## Credits

Prompts and sample images come from [EvoLinkAI/awesome-gpt-image-2-API-and-Prompts](https://github.com/EvoLinkAI/awesome-gpt-image-2-API-and-Prompts), released under CC0-1.0. Thank you to its authors and contributors.

## License

Code is released under the [MIT License](LICENSE). Prompt and image content follows its original CC0-1.0 license.
