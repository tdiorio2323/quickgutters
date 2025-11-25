# Quick Gutters Website

A complete, deployment-ready website for Quick Gutters - a gutter services company in Providence, Rhode Island.

## File Structure

```
quickgutters/
├── index.html                      # Homepage
├── services/
│   ├── gutter-installation.html    # Installation service page
│   ├── gutter-repair.html          # Repair service page
│   ├── gutter-cleaning.html        # Cleaning service page
│   ├── gutter-guards.html          # Gutter guards service page
│   └── downspout-services.html     # Downspout service page
└── README.md                       # This file
```

## Before You Deploy

### 1. Update Contact Information

Search and replace these placeholder values in ALL files:

| Placeholder | Replace With |
|-------------|--------------|
| `(401) 555-1234` | Your real phone number |
| `4015551234` | Your real phone number (no formatting) |
| `info@quickguttersri.com` | Your real email address |

### 2. Update Business Details (Optional)

- Company founding year (currently shows "since 2009")
- Stats numbers (years experience, homes serviced, etc.)
- Service area cities
- Business hours

### 3. Add Real Images (Recommended)

The current design uses emoji icons. For a more professional look:
- Add a company logo
- Add photos of completed work
- Add team photos
- Replace the map placeholder with a Google Maps embed

## Deployment Options

### Option 1: Netlify (Easiest - Free)

1. Go to [netlify.com](https://netlify.com) and create an account
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the `quickgutters` folder
4. Done! You'll get a URL like `random-name.netlify.app`

**To add your custom domain:**
- Go to Site settings → Domain management
- Click "Add custom domain"
- Follow the DNS instructions provided

### Option 2: Vercel (Free)

1. Go to [vercel.com](https://vercel.com) and create an account
2. Click "Add New" → "Project"
3. Choose "Upload" and drag your folder
4. Done!

### Option 3: Traditional Hosting (Bluehost, HostGator, etc.)

1. Purchase hosting and domain
2. Access your hosting control panel
3. Go to File Manager or use FTP
4. Upload all files to the `public_html` folder
5. Make sure `index.html` is in the root

## Making the Contact Form Work

The current form shows an alert message. To receive actual submissions:

### Option A: Netlify Forms (if using Netlify)
Add `netlify` attribute to the form tag:
```html
<form netlify name="contact">
```

### Option B: Formspree (any host)
1. Sign up at [formspree.io](https://formspree.io)
2. Create a form and get your endpoint
3. Change the form to submit to Formspree:
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

### Option C: EmailJS (client-side)
Use [emailjs.com](https://emailjs.com) for a JavaScript-based solution.

## Adding Google Analytics

Add this code just before `</head>` in all HTML files:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Replace `GA_MEASUREMENT_ID` with your actual Google Analytics ID.

## Adding Google Maps

Replace the map placeholder in `index.html` with an embed:

1. Go to [Google Maps](https://maps.google.com)
2. Search for your business location
3. Click Share → Embed a map
4. Copy the iframe code
5. Replace the `.area-map` div content with the iframe

## SSL Certificate

Most modern hosts (Netlify, Vercel) include free SSL automatically. For traditional hosting, enable the free Let's Encrypt certificate in your hosting control panel.

## Support

This website was built with HTML, CSS, and vanilla JavaScript. No build process or dependencies required.
