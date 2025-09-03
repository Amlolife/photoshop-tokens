# 🎨 AmloGen Photoshop Plugin Token Purchase

A dedicated website for purchasing tokens to use with the AmloGen AI generation plugin in Photoshop.

## ✨ Features

- **Simple Token Purchase**: 5 different token packages with savings
- **Secure Payment**: Integrated with Mayar payment system
- **Instant Token Generation**: Get your token code immediately after payment
- **Responsive Design**: Works on desktop and mobile devices
- **No Authentication Required**: Simple purchase flow for Photoshop users

## 🚀 Quick Start

### 1. Fork This Repository
Click the "Fork" button at the top right of this page to create your own copy.

### 2. Enable GitHub Pages
1. Go to your forked repository
2. Click "Settings" tab
3. Scroll down to "Pages" section
4. Select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"

### 3. Customize (Optional)
- Edit `index.html` to change branding, colors, or pricing
- Update the Mayar API endpoints if needed
- Modify the token generation logic

### 4. Your Website is Live!
Your token purchase website will be available at:
```
https://yourusername.github.io/photoshop-tokens/
```

## 💰 Token Packages

| Package | Tokens | Price (IDR) | Savings |
|---------|--------|--------------|---------|
| Starter | 1 | 2,000 | - |
| Basic | 25 | 39,000 | 11,000 |
| **Popular** | **50** | **69,000** | **31,000** |
| Premium | 75 | 95,000 | 55,000 |
| Pro | 100 | 119,000 | 81,000 |

## 🔧 How It Works

1. **User clicks "Buy Now"** on any package
2. **Payment invoice created** via Mayar API
3. **User completes payment** on Mayar's secure page
4. **Payment status monitored** automatically
5. **Token code generated** and displayed after successful payment
6. **User copies token** and uses it in Photoshop plugin

## 🛠️ Technical Details

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with gradients and animations
- **JavaScript**: ES6+ with async/await for API calls
- **Responsive**: Mobile-first design approach

### Backend Integration
- **Mayar API**: For payment processing
- **Webhook Support**: For payment status updates
- **Token Generation**: Unique 32-character codes

### API Endpoints Used
- `POST /api/mayar/create` - Create payment invoice
- `GET /api/mayar/invoice/{id}` - Check payment status

## 📱 User Flow

```
User visits website → Selects package → Clicks Buy Now → 
Redirected to Mayar → Completes payment → Returns to website → 
Token generated → User copies token → Uses in Photoshop
```

## 🎯 Benefits of This Approach

- ✅ **No complex authentication** - Simple purchase flow
- ✅ **Hosted on GitHub Pages** - Free hosting, reliable
- ✅ **Uses existing Mayar setup** - No new payment system needed
- ✅ **Instant token delivery** - No waiting for manual processing
- ✅ **Professional appearance** - Builds trust with users
- ✅ **Easy to maintain** - Single HTML file, simple updates

## 🔒 Security Features

- **HTTPS only** (GitHub Pages requirement)
- **No sensitive data stored** on the website
- **Payment processing** handled by Mayar
- **Token generation** happens client-side after payment verification

## 📝 Customization

### Change Branding
Edit the logo and colors in the CSS:
```css
.logo {
    background: linear-gradient(45deg, #YOUR_COLOR1, #YOUR_COLOR2);
}
```

### Update Pricing
Modify the token packages in the HTML:
```html
<div class="package">
    <div class="package-title">Your Package</div>
    <div class="token-count">100</div>
    <div class="price">99,000</div>
    <button onclick="purchaseTokens(100, 99000)">Buy Now</button>
</div>
```

### Change API Endpoints
Update the fetch URLs in the JavaScript:
```javascript
const response = await fetch('YOUR_MAYAR_API_ENDPOINT', {
    // ... rest of the code
});
```

## 🚀 Deployment Options

### GitHub Pages (Recommended)
- Free hosting
- Automatic HTTPS
- Easy updates via Git push
- Reliable uptime

### Netlify
- Drag and drop deployment
- Custom domain support
- Form handling
- Analytics

### Vercel
- Fast deployment
- Edge functions support
- Custom domains
- Performance monitoring

## 📞 Support

For technical support or questions:
- **Email**: support@amlogen.site
- **Website**: https://amlogen.site
- **Documentation**: Check the main AmloGen repository

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Made with ❤️ by AmloGen Team**
