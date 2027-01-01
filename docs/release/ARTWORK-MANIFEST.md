# Space Sprout Sleuth release artwork

[Repository](https://github.com/InterstellarHarvest/Space-Sprout-Sleuth)

**Approved selections** — Browser B (Sprout helmet), promotional A (The Space Detective), loading P2 (Space Noir).

## Sources and production notes

The original game references are sprites/title_sprout.png, sprites/scene_iss.png and sprites/title_poster.png. P2 adapts the selected space detective scene with the original coat, spotlight and tagline. The new painted covers and pixel concepts were generated for this project. The 16 px variant was drawn separately. Larger icons use nearest-neighbor scaling.

The original promotional PNG retains the approved native resolution. The 2560 px master is a Lanczos enlargement with no additional native detail. The illustration-only PNG reconstructs the area behind the original type and is provided as an editing aid. The web format extends the lower foreground vertically to preserve the artwork at both sides. The exported title is slightly smaller and inset for share-card clearance. The transparent loading canvas centers a 480 × 640 cover. The game supplies the starfield, vignette and start prompt. Check prompt contrast in the game during integration.

## Verification

The three ICO frames match their PNG counterparts. Maskable foreground pixels fit inside the central 40% radius. Light and dark surfaces, circle and rounded masks are simulated in the review sheet. Live browser and device integration is outside this package. Square concepts were declined.

## File inventory

| Path | Pixels | Bytes | Background | Use |
|---|---|---:|---|---|
| `icons/apple-touch-icon.png` | 180×180 | 3364 | Opaque #20618a | Apple home screen, square corners |
| `icons/favicon-16x16.png` | 16×16 | 461 | Transparent | Tab icon |
| `icons/favicon-32x32.png` | 32×32 | 1897 | Transparent | Bookmark icon |
| `icons/favicon-48x48.png` | 48×48 | 3430 | Transparent | Search and high-density icon |
| `icons/favicon.ico` | 16×16, 32×32, 48×48 | 15086 | Transparent | Browser multi-resolution icon |
| `icons/icon-192.png` | 192×192 | 3535 | Transparent | Home screen shortcut |
| `icons/icon-512.png` | 512×512 | 5460 | Transparent | Large application icon |
| `icons/icon-maskable-512.png` | 512×512 | 5200 | Opaque #20618a | Masked home screen shortcut |
| `loading/sprites/title_poster.png` | 960×640 | 731319 | Transparent sides | First-load poster for sprites/title_poster.png |
| `masters/icon-master.png` | 1440×1440 | 15039 | Transparent | Lossless pixel master enlarged from the approved 36-cell grid |
| `masters/illustration-only.png` | 1774×887 | 2510245 | Opaque | Text-free retouch for future typesetting |
| `masters/loading-master.png` | 1086×1448 | 3282288 | Opaque | P2 portrait source |
| `masters/promotional-master.png` | 2560×1280 | 4604904 | Opaque | Lossless enlarged landscape master |
| `masters/promotional-original.png` | 1774×887 | 2854351 | Opaque | Native approved landscape artwork |
| `review/icon-comparison.png` | 920×694 | 52108 | Opaque | Tab, bookmark, search and mobile mask proof |
| `review/social-comparison.png` | 836×934 | 1466172 | Opaque | Landscape format comparison |
| `social/github-social-preview.jpg` | 1280×640 | 502759 | Opaque | Repository social preview |
| `social/social-preview.jpg` | 1200×630 | 462821 | Opaque | Web sharing and Open Graph |

## SHA-256 for all artwork and proofs

```text
a32fc5b59f60f922b23f8c8048335d94ed50abde85e1d58b14613948f2715a3e  icons/apple-touch-icon.png
44feb9c468f10960327ef1b39c6ecbfb783daa5f810741546e0714dfacdb9296  icons/favicon-16x16.png
64947b56af3d8b58440f974fd6fb4f42f486fb35d92793ecccec0293491d2d0e  icons/favicon-32x32.png
bc71348ea68ee12bd3ee8dcdb901d54008ce58cc7b5e650f47c7157cd596944c  icons/favicon-48x48.png
5c65c9f83bbdb9d9596a9b093f0f2113c9d095ec66632e85c9d4188e9714283f  icons/favicon.ico
a24447d1f4075cdb3498d702f470153ee0aeaa678ab2d8f0cfeede0370f21cf2  icons/icon-192.png
c0098cc552b25060e75e1151563978a25ed5eceae6d4cbdfdb6bad827c9f6fad  icons/icon-512.png
fe54c416699feb3cd0f48ade6505c70edda1f359abfa6491c3ecc054f35712d5  icons/icon-maskable-512.png
3f5a2ac16d6769b1dd5562010f9dce9d03bba305efe66c547d8ac809593bf881  loading/sprites/title_poster.png
1fac925836a385071519609656eae1a1db9b3fe87f79f57084fdf59b4fe80269  masters/icon-master.png
c05dbf904d173dee50ae3d6f19f0ef5d20ec4fb4a279e692a31c416af1b1061b  masters/illustration-only.png
f685bb494ca4344b060e24009bc05b36568c00816be521508ff6eb3007e1aae9  masters/loading-master.png
b5a546d29948bd56cddbadeccce0a07284360309b5358c06117880807c644f20  masters/promotional-master.png
5cd9ac241ed888248e7d403d29c3379eafe4ebbce158be7a42776a423e617471  masters/promotional-original.png
69ce698d33594ecd545ddad95e883b95eb4f3e638cbd8def1d36bc4463872b69  review/icon-comparison.png
96f282f8e026ed0e0aefd4862b977ab21f88ddc70d9a3c4abd4773c6567e6d95  review/social-comparison.png
15710de55fca32949f6903d2b6006bfacb06c54599638be0620837221ebbd5d0  social/github-social-preview.jpg
1c09c7f11e53ec54ccfa8c28ab7128843db8383ecf31e115cb319c64ae1794ca  social/social-preview.jpg
```

## Repository paths

The inventory and checksums above use the original package paths.

- `icons/*` and `social/social-preview.jpg` live in `site/` at the project root.
- `social/github-social-preview.jpg` is [the README and repository image](github-social-preview.jpg). GitHub requires a separate upload in Settings → Social preview.
- `masters/*` live alongside this record under `masters/`. The games do not load them.
- The review sheets remain in the source package only.
- `loading/sprites/title_poster.png` replaces `sprites/title_poster.png` directly.
