# NWU PUK Choir Registration System

A web-based member registration system for the NWU PUK Choir with Excel export functionality.

## 🔗 Links

After hosting, your links will be:

- **Member Registration Form:** `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
- **Admin Dashboard:** `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/admin.html`

## 🔐 Admin Password

Default password: `BekwaamChoir`

To change it, edit `admin.html` and find this line near the top:
```javascript
const ADMIN_PASSWORD = "BekwaamChoir";
```

## ⚠️ Important Note About Data Storage

This app uses **localStorage** which means:
- Data is stored in each user's browser
- Members' submissions stay on THEIR device
- You won't see their data in YOUR admin panel automatically

### Solution: Use Google Forms or a Backend

For real data collection from multiple users, consider:
1. **Google Forms** - Free, easy, exports to Sheets
2. **Add Google Sheets integration** (instructions in admin.html comments)

## Features

### Member Form (index.html)
- ✅ Beautiful bilingual form (English/Afrikaans)
- ✅ All required choir registration fields
- ✅ Mobile-friendly responsive design
- ✅ Success confirmation after submission

### Admin Dashboard (admin.html)
- ✅ Password protected access
- ✅ View all member submissions
- ✅ Search functionality
- ✅ Export to Excel (.xlsx)
- ✅ Delete individual or all entries

## File Structure

```
├── index.html      # Member registration form (public)
├── admin.html      # Admin dashboard (password protected)
└── README.md       # This file
```

## License

For NWU PUK Choir use.
