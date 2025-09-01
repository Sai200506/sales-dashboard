# Deployment Guide

## Hosting Platforms

This Sales Dashboard is ready to deploy on various hosting platforms. Here are the options:

### 🚀 Free Hosting Options:

## 1. **Heroku** (Recommended for beginners)
1. Create a Heroku account at https://heroku.com
2. Install Heroku CLI
3. From your project directory:
   ```bash
   heroku create your-app-name
   git add .
   git commit -m "Deploy sales dashboard"
   git push heroku main
   ```

## 2. **Railway** (Already configured!)
1. Create account at https://railway.app
2. Connect your GitHub repository
3. Railway will automatically detect the `railway.toml` configuration
4. Deploy with one click!

## 3. **Render**
1. Create account at https://render.com
2. Connect your GitHub repository
3. Choose "Web Service"
4. Use these settings:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `waitress-serve --port=$PORT app:app`

## 4. **PythonAnywhere**
1. Create account at https://www.pythonanywhere.com
2. Upload your files using their file manager
3. Configure a web app with Flask
4. Point to your `app.py` file

## 5. **Replit**
1. Import your GitHub repository to Replit
2. Replit will auto-detect it's a Python Flask app
3. Click "Run" to deploy

### 💰 Paid Hosting Options:

## **DigitalOcean App Platform**
- More robust for production use
- Automatic scaling
- Custom domains included

## **Google Cloud Run**
- Containerized deployment
- Pay per request
- Highly scalable

---

## Pre-Deployment Checklist ✅

- [x] **requirements.txt** - All dependencies listed
- [x] **Procfile** - Web server configuration 
- [x] **runtime.txt** - Python version specified
- [x] **.gitignore** - Excludes unnecessary files
- [x] **Environment variables** - SECRET_KEY configurable
- [x] **Production settings** - Debug mode disabled
- [x] **File uploads** - Directory structure preserved
- [x] **Static files** - CSS/JS files included

## Environment Variables

Set these on your hosting platform:

- `SECRET_KEY` - A secure random string for session security
- `PORT` - Port number (usually set automatically by hosting platform)

## File Structure for Deployment

```
sales_dashboard_project/
├── app.py              # Main application
├── requirements.txt    # Python dependencies  
├── Procfile           # Web server config
├── runtime.txt        # Python version
├── railway.toml       # Railway config
├── .gitignore         # Git ignore rules
├── templates/         # HTML templates
├── static/           # CSS/JS files
└── uploads/          # File upload directory
```

## Testing Deployment Locally

Test the production setup locally:

```bash
# Install waitress (production server)
pip install waitress

# Run with waitress (same as production)
waitress-serve --port=5000 app:app
```

## Troubleshooting

### Common Issues:
1. **Upload directory missing** - Ensure `uploads/.gitkeep` is committed
2. **Dependencies not installing** - Check `requirements.txt` format
3. **Static files not loading** - Verify file paths in templates
4. **Charts not showing** - Check if Plotly CDN is accessible

### Debug Production Issues:
- Check hosting platform logs
- Verify all environment variables are set
- Test file upload functionality
- Confirm database/file permissions

## Security Notes

- Never commit sensitive data to Git
- Use environment variables for secrets
- File uploads are limited to 16MB
- Only CSV/Excel files are accepted
- Uploaded files are stored temporarily

## Performance Tips

- Consider adding file cleanup for old uploads
- Monitor memory usage with large datasets
- Add caching for repeated data processing
- Optimize pandas operations for large files

---

Your Sales Dashboard is now ready for production deployment! 🎉
