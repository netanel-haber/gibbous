# Gibbous

Pleasant GitHub

## Features

- The 🌔/🌘 button in GitHub's header turns everything on or off.
- Does nothing on phone-sized windows.
- Hover a file in a repo to hide it, like CNAME. 👀 above the files shows it again.
- Hides clutter like the Copilot button and Suggested workflows.
- If you have a fork, the upstream repo links to it.
- On repos you own, can push to, or forked, the sidebar loses topics, links, stats, Watch and Fork. Releases get a Tags panel next to them. Contributors and languages move to tabs next to README.
- Repos where you have open pull requests show a My pull requests tab, open by default. The license, code of conduct, contributing and security tabs move into a ⋯ menu.
- Pull requests show a second +/− count that ignores whitespace, like `?w=1`. Click it to hide whitespace in the diff.
- Each diff hunk gets a Viewed checkbox that folds it to its `@@` line. A later push that changes the hunk unfolds it. Works in Changes and in the classic Files view.
- When a link points into a large diff that GitHub skipped, Gibbous loads the diff and scrolls to the line.
- In pull request conversations, a quote links to the comment it quotes, and that comment links back.
- Mermaid diagrams open in a lightbox. Scroll or double-click to zoom, drag to pan, Esc to close.

### Try the Mermaid lightbox

With Gibbous on, click Enlarge on this diagram. Scroll or double-click to zoom, drag to pan, 0 to refit, Esc to close.

```mermaid
sequenceDiagram
    participant Client
    participant GPUWatermarkSampler
    participant GumbelWatermark
    participant Detector

    Client->>GPUWatermarkSampler: Configure sampler
    loop Every generated token
        GPUWatermarkSampler->>GumbelWatermark: Sample logits with token context
        GumbelWatermark-->>GPUWatermarkSampler: Return watermarked token
    end
    Client->>Detector: Submit generated token IDs
    Detector-->>Client: Return score, p-value, and watermark flag
```

## Install

[![Add to Chrome](https://img.shields.io/badge/add_to-chrome-e6c96f?style=for-the-badge&labelColor=161b22)](https://chromewebstore.google.com/detail/gibbous/lnphgkabifjbccgmlllieihejkmplffe)

[Privacy policy](https://netanel-haber.github.io/gibbous/privacy.html)

<p align="center">
  <a href="https://www.flickr.com/photos/john-spade/6680460959/">
    <img src="https://live.staticflickr.com/7022/6680460959_fb8336eb3a_k.jpg" width="2048" height="2048" alt="Moon Waxing Gibbous January 2012">
  </a>
</p>

<p align="center">
  <a href="https://www.flickr.com/photos/john-spade/6680460959/">Moon Waxing Gibbous January 2012</a>
  by <a href="https://www.flickr.com/photos/john-spade/">daspader</a>, licensed under
  <a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a>.
</p>
