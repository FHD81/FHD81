<a href="https://github.com/FHD81/media-enhancement"><img src="images/media-enhancement.png" alt="Media Enhancement: smoother, sharper video in MPC-HC for Windows PCs with an NVIDIA RTX graphics card" width="100%"></a>

# My Story

I'm Fahad, or **FHD81** here on GitHub.

One of the reasons I created [Media Enhancement](https://github.com/FHD81/media-enhancement) was to improve on something my TV already did.

My TV has a 120 Hz OLED panel and uses Sony’s XR OLED Motion technology, which generates additional frames between the original ones to make movement appear smoother.

Now, I know motion smoothing is a controversial subject among movie enthusiasts, but I happen to enjoy it.

What bothered me was how inconsistent it could be. One moment, a scene would look beautifully smooth, and the next, the movement would become noticeably jerky. Once I started noticing it, it became increasingly difficult to ignore.

Back in August 2026, I had an NVIDIA RTX 5060 sitting inside my media center PC, connected to that very same TV.

That's when I started wondering.

**What if I could get my graphics card to do the frame generation before the video even reached the TV?**

MPC-HC has always been my favorite media player, and I had no intention of replacing it. I wanted to develop my own frame generation solution that would work within my existing setup, giving me greater control over how motion was processed.

The original objective was fairly straightforward. Take a movie running at 24 fps, generate four additional frames between each pair of original frames and deliver 120 fps to match my television's refresh rate.

How difficult could that be?

As it turns out, considerably more difficult than I had anticipated.

What began as a personal experiment gradually developed into something much larger. Once I started making progress, I found myself wanting the same experience when watching YouTube. That's where the browser extension came from.

I kept adding features such as video upscaling, film grain removal and sharpening, simply because they were things I personally enjoyed or felt would improve my viewing experience.

Eventually, I shared what I had built with a few close friends.

I was trying to get more frames out of my graphics card. They wanted to know what I could do with their old videotapes.

And that's how the Converter came about.

**[Continue reading → Behind Media Enhancement](https://github.com/FHD81/media-enhancement/blob/main/docs/behind-media-enhancement.md)** · [Watch the demonstration](https://youtu.be/lxDA9dlAr_A)

---

### Media Enhancement

Smoother, sharper video in MPC-HC on Windows PCs with an NVIDIA RTX graphics card.

- **Upscaling** to your display with NVIDIA Video Super Resolution.
- **Frame generation** from 2× to 10×, or matched to your display's refresh rate (RTX 40 and 50 series).
- **Film grain removal**, and **sharpening** that sharpens edges without halos.
- **Converter** (preview): the same enhancements in a new video file that plays anywhere.
- **Browser extension** for Chrome, Edge, Brave and Firefox: upscaling and frame generation for video in web pages, through WebGPU, so not only on NVIDIA cards.

https://github.com/user-attachments/assets/4eaf30e4-067b-4c37-8afa-46ca031bc868

*Left: the original at 24 fps. Right: Media Enhancement at 60 fps with VSR upscaling and frame generation. Film: Tears of Steel, (CC) Blender Foundation | mango.blender.org, CC BY 3.0.*

**[Download the latest release](https://github.com/FHD81/media-enhancement/releases/latest)** · [Project page](https://github.com/FHD81/media-enhancement) · [Announcements](https://github.com/FHD81/media-enhancement/discussions/categories/announcements)

Free. An independent project, not affiliated with NVIDIA or the MPC-HC project.
