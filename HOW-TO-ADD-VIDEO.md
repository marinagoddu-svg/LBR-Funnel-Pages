# 🎬 How to Add Your Hero Video

Your video file is **51MB** which is too large to store directly in this project. Here are your options:

## Option 1: Upload to Video Hosting (Recommended)

### A. YouTube (Free & Easy)
1. Upload your video to YouTube
2. Set it as "Unlisted" (only people with link can see)
3. Use YouTube embed code

**In `index.html`, replace line 22-25 with:**
```html
<div class="hero-video-embed">
    <iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID?autoplay=1&mute=1&loop=1&controls=0&playlist=YOUR_VIDEO_ID" 
            frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
</div>
```

**Add to `css/style.css`:**
```css
.hero-video-embed {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
}

.hero-video-embed iframe {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

### B. Vimeo (Professional)
1. Upload to Vimeo
2. Get embed code
3. Replace the YouTube iframe with Vimeo embed

### C. Cloudinary / AWS S3 (Best Performance)
1. Upload video to Cloudinary or AWS S3
2. Get public URL
3. Use in video tag:

```html
<video class="hero-video" autoplay muted loop playsinline>
    <source src="YOUR_CLOUDINARY_OR_S3_URL" type="video/mp4">
</video>
```

## Option 2: Use Background Image Instead

Replace the video section with a static hero image:

**In `index.html`, replace line 22-25 with:**
```html
<div class="hero-image" style="background-image: url('images/hero-image.jpg');"></div>
```

**Add to `css/style.css`:**
```css
.hero-image {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-size: cover;
    background-position: center;
    z-index: 1;
}
```

## Option 3: Remove Video Entirely

The hero section works perfectly without video! The gradient overlay background looks professional on its own.

Just delete lines 22-25 in `index.html` and keep the gradient overlay.

---

## 📌 Current Status

Right now, the page shows a gradient background with placeholder text "Your Hero Video Goes Here" in the hero section. Everything else works perfectly!

Choose the option that works best for you and update the code accordingly.