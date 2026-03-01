# 🚀 Deployment Guide - Lower Back Rehabber Sales Page

## Files You Need to Upload to Content Creator Machine

### **1. Main Files (Required)**
- `index.html` - Main sales page
- `css/style.css` - All styling
- `js/main.js` - JavaScript functionality

### **2. Folder Structure**
```
your-project/
├── index.html
├── css/
│   └── style.css
└── js/
    └── main.js
```

---

## 🎯 Why Images Disappear

**Problem:** All images are currently hosted on external URLs:
- Example: `https://www.genspark.ai/api/files/s/...`
- Example: `https://storage.googleapis.com/msgsndr/...`

**Solution Options:**

### **Option 1: Keep External URLs (Easiest)**
✅ **No changes needed** - images load from their current URLs
✅ **Advantage:** Fast, no file uploads needed
⚠️ **Disadvantage:** If external URLs change, images will break

### **Option 2: Download and Upload Images**
1. Download all images from their URLs
2. Upload images to Content Creator Machine
3. Update all image URLs in `index.html` to match your uploaded paths

---

## 🎨 Why White Sides Appear

**Problem:** CSS file not loading or path is incorrect

**Solution:**

### **Check Your File Structure:**
When uploading to Content Creator Machine, ensure:
1. Create a folder named `css`
2. Upload `style.css` into the `css` folder
3. Create a folder named `js`
4. Upload `main.js` into the `js` folder
5. Upload `index.html` to the root

### **CSS Path in HTML:**
Make sure this line is in your `index.html` (between `<head>` tags):
```html
<link rel="stylesheet" href="css/style.css">
```

---

## 📋 Step-by-Step Upload Process

### **For Content Creator Machine:**

1. **Log into your Content Creator Machine dashboard**

2. **Go to Pages/Funnels section**

3. **Create a new page or funnel**

4. **Upload files in this order:**
   - Create folder structure: `css/` and `js/`
   - Upload `style.css` into `css/` folder
   - Upload `main.js` into `js/` folder
   - Upload `index.html` to root

5. **Preview the page**
   - Check if CSS loads (colors should appear)
   - Check if images load
   - Check if videos play

6. **If CSS doesn't load:**
   - Check the file path: `css/style.css` (not `CSS/style.css` - case sensitive!)
   - Make sure the folder structure matches exactly

7. **If images don't load:**
   - They should load from external URLs automatically
   - If not, contact Content Creator Machine support to allow external image URLs

---

## 🔧 Alternative Solution

### **Use the Published URL from Genspark:**

Instead of copying files:
1. Click the **"Publish" tab** here in Genspark
2. Publish your project
3. Get the live URL (e.g., `https://your-project.genspark.ai`)
4. In Content Creator Machine, create a redirect or embed this URL
5. **Advantage:** Everything works perfectly, no file management needed

---

## 🎬 Video URLs (Already Configured)

All videos are already using proper URLs:
- Hero video: `https://storage.googleapis.com/msgsndr/.../68dbe997380f78307cdb77dc.mp4`
- Week 1-2: `https://storage.googleapis.com/msgsndr/.../6804da2b29d629896935cd77.mp4`
- Week 3-4: `https://storage.googleapis.com/msgsndr/.../68125a774d0d3dc3088e4565.mp4`
- Week 5-6: `https://storage.googleapis.com/msgsndr/.../698474b10708e44f89ce2d44.mp4`
- Week 7-8: `https://storage.googleapis.com/msgsndr/.../68c85f9b1708d0a133bf3f89.mp4`

These should work automatically!

---

## 📞 If You Still Have Issues

**Contact Content Creator Machine Support and ask:**
1. "How do I upload a custom HTML page with CSS and JS files?"
2. "Do you allow external images from genspark.ai and storage.googleapis.com?"
3. "Can you check why my CSS file (css/style.css) isn't loading?"

---

## ✅ Quick Checklist

Before going live, verify:
- [ ] CSS loads (page has colors, not white)
- [ ] All images load (logo, product boxes, testimonials)
- [ ] All videos play (hero + 4 module videos)
- [ ] All buttons link to checkout URL
- [ ] Page is responsive on mobile
- [ ] 7-day guarantee text appears in all locations

---

## 🎯 Recommended Approach

**BEST OPTION:**
1. Publish here in Genspark using the Publish tab
2. Get the live URL
3. Use that URL in your Content Creator Machine funnel
4. Everything works perfectly with no file management!

**ALTERNATIVE:**
1. Download all 3 files (index.html, css/style.css, js/main.js)
2. Upload to Content Creator Machine maintaining folder structure
3. Test thoroughly before going live

---

Need help? Let me know which method you'd like to use and I'll guide you through it! 🚀
