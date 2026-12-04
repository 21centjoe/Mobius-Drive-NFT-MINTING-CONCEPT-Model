Adding a fractal art tab to the file now. It will be saved as a new copy, so the last version stays as it is.

I took "fractiles" to mean fractals and added a **Fractal Art** tab to a new copy, `mobius_mint_v2.html`. The first version is unchanged. The script passes a syntax check, but I haven't opened it in a browser, so test it before you rely on it.

**What the tab does**
- Each seed deterministically picks one of 5 fractal types: Mandelbrot, Julia, Burning Ship, Tricorn or Multibrot 3.
- The seed also sets the zoom, location, iteration count and a random color palette, so the images come out in many different colors.
- Roll 6 new shows six clickable thumbnails. Clicking one renders it at 512 or 1024 px.
- Seeds that would produce a mostly blank or solid image are rejected automatically.
- The attributes (type, seed, iterations, zoom, color cycles, palette phase, generator version) are filled in for you.
- **Download PNG + send to Mint Prep** saves the PNG and puts the hash of that same file into Mint Prep, so the hash matches what you upload. It also fills in the name, description and attributes, and flags exact duplicates of images you've sent from this page in the same session.

**Limits, shown in a red box on the tab**
- It can't guarantee an image is one of a kind. Duplicates are only checked within a session, not against other collections or the chain.
- A seed only reproduces its image in this file version, so changing the code changes the images.
- You still upload the PNG to IPFS or Arweave yourself.
- It doesn't mint; that still happens on the services listed in the Mint Prep tab.

The fractal tab is still standalone. Upload `ternary_desktop.html` and I'll merge the three tabs into Trit Desktop as apps, in a separate copy.
