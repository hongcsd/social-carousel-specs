# Social Carousel & Multi-Platform Launch Specs (2026)

A lightweight, machine-readable reference specification (`JSON` + `CSV`) for turning a product page, help article, or changelog into **4-slide visual carousels** and **platform-native launch copy** across TikTok Photo Mode, X, Reddit, LinkedIn, and Show HN.

Maintained alongside **[PageToPosts](https://pagetoposts.com/)** — a free browser-based URL to TikTok carousel maker and website-to-social-posts generator (no sign-up required for your first complete 4-slide PNG + 6-caption ZIP).

## Quick Reference Matrix

| Platform | Aspect Ratio | Standard PNG | 2K Export | Slides | Target Copy Length | Workflow Guide |
| --- | --- | --- | --- | ---: | ---: | --- |
| **TikTok Photo Mode** | `4:5` portrait | `1080 × 1350` | `2160 × 2700` | `4` | `≤ 360 chars` | [URL to TikTok Carousel](https://pagetoposts.com/url-to-tiktok-carousel) |
| **X (Single Post)** | `1:1` or `4:5` | `1080 × 1080` | `2160 × 2700` | `1` | `≤ 210 chars` | [URL to X Thread](https://pagetoposts.com/url-to-x-thread) |
| **X (4-Part Thread)** | `4:5` or `1:1` | `1080 × 1350` | `2160 × 2700` | `4` | `≤ 260 chars/tweet` | [URL to X Thread](https://pagetoposts.com/url-to-x-thread) |
| **Reddit Maker Post** | Text-first | Optional | Optional | `0` | Title `≤ 105` / Body `≤ 520` | [URL to X Thread & Reddit](https://pagetoposts.com/url-to-x-thread) |
| **LinkedIn Carousel** | `1:1` square | `1080 × 1080` | `2160 × 2160` | `4` | `≤ 520 chars` | [Blog Post to Carousel](https://pagetoposts.com/turn-blog-post-into-carousel) |
| **Show HN Comment** | Text-only | None | None | `0` | `≤ 520 chars` | [Website to Social Posts](https://pagetoposts.com/website-to-social-media-posts) |

## Four-Slide Tutorial Anatomy

Instead of cramming marketing slogans into 10 dense slides, high-completion product tutorials follow a strict 4-card arc:

1. **Slide 01 (`01.png`) — Specific Hook Question:** Name the exact problem a user hits right before trying your product (e.g., *"Need a JPG under 200 KB?"*).
2. **Slide 02 (`02.png`) — Safe First Step:** One concrete opening action using real UI labels.
3. **Slide 03 (`03.png`) — Key Action / Threshold:** The exact setting, constraint, or number that solves the problem.
4. **Slide 04 (`04.png`) — Verifiable Check:** How the reader confirms the output worked before publishing or submitting.

See [`examples/photofit-4-slide-walkthrough.json`](examples/photofit-4-slide-walkthrough.json) or inspect the full interactive walkthrough and downloadable 4:5 / 1:1 sample ZIPs on the [PageToPosts Four-Slide Guide](https://pagetoposts.com/guide).

## Repository Files

- [`data/platform-specs.json`](data/platform-specs.json) — Structured JSON specification for scripts, prompt builders, and validators.
- [`data/platform-specs.csv`](data/platform-specs.csv) — Flat CSV table for spreadsheets and analytics tools.
- [`examples/photofit-4-slide-walkthrough.json`](examples/photofit-4-slide-walkthrough.json) — Concrete 4-slide tutorial example structure.

## License

MIT — free to reuse in open-source tools, prompt pipelines, and creator workflows.
