# Immunity Networks Website

This is the official website for Immunity Networks, a networking solutions company.

## Deployment to Vercel

### Prerequisites
- A Vercel account (sign up at [vercel.com](https://vercel.com))
- Git installed on your machine

### Deployment Steps

#### Option 1: Deploy via Vercel CLI (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy the project**
   ```bash
   vercel
   ```

4. **Follow the prompts:**
   - Set up and deploy: `Y`
   - Which scope: Select your account
   - Link to existing project: `N`
   - Project name: `immunitynetworks` (or your preferred name)
   - Directory: `./` (current directory)
   - Override settings: `N`

5. **Your site will be deployed and you'll get a URL like:**
   ```
   https://immunitynetworks.vercel.app
   ```

#### Option 2: Deploy via GitHub Integration

1. **Push your code to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/immunitynetworks.git
   git push -u origin main
   ```

2. **Connect to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will automatically detect the configuration

#### Option 3: Drag & Drop Deployment

1. **Zip your project:**
   - Select all files in the root directory
   - Create a ZIP file

2. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Choose "Upload Template"
   - Drag and drop your ZIP file

### Configuration

The project includes a `vercel.json` file that:
- Configures static file serving
- Sets up proper routing for HTML files
- Points to the `public_html` directory as the output directory

### Custom Domain

After deployment, you can add a custom domain:
1. Go to your project dashboard on Vercel
2. Click "Settings" → "Domains"
3. Add your domain (e.g., `immunitynetworks.com`)
4. Follow the DNS configuration instructions

### Environment Variables

If you need to add environment variables:
1. Go to your project dashboard on Vercel
2. Click "Settings" → "Environment Variables"
3. Add any required variables

### Troubleshooting

- **404 errors**: Make sure all file paths in your HTML files are relative to the `public_html` directory
- **Assets not loading**: Check that CSS, JS, and image paths are correct
- **PHP files**: Note that Vercel doesn't support PHP. If you have PHP functionality, you'll need to convert it to static HTML or use serverless functions

### Support

For deployment issues, check:
- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Community](https://github.com/vercel/vercel/discussions) 