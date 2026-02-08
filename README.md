# iCoder - Heaven for Programmers

A responsive Bootstrap-based website for a programming blog and community platform. This is a modern, feature-rich web application built with HTML5, CSS3, and Bootstrap 4.

## Features

- **Responsive Design**: Mobile-friendly layout that works on all devices
- **Bootstrap 4**: Built with the popular Bootstrap framework
- **Multiple Pages**:
  - Home (index.html) - Landing page with carousel and featured posts
  - About (about.html) - About the platform and its story
  - Contact (contact.html) - Contact form for user inquiries
  - Tutorials (tutorial.html) - Bootstrap component showcase
- **Interactive Elements**:
  - Carousel slider on homepage
  - Login and Sign Up modals
  - Contact forms
  - Responsive navigation bar
  - Search functionality

## Project Structure

```
icoder/
├── index.html          # Homepage with carousel and featured content
├── about.html          # About page with team/company information
├── contact.html        # Contact form page
├── tutorial.html       # Bootstrap components tutorial/showcase
├── _config.yml         # Jekyll configuration for GitHub Pages
├── README.md           # This file
└── images/             # Image assets
    ├── 1.jpg, 2.jpg, 3.jpg       # Carousel images
    ├── about-1.jpg, about-2.jpg, about-3.jpg  # About page images
    └── thumb1.jpg, thumb2.jpg, thumb3.jpg    # Thumbnail images
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Git (for cloning and deployment to GitHub Pages)

### Running Locally

1. Clone this repository:
```bash
git clone https://github.com/kmahima138-glitch/icoder.git
cd icoder
```

2. Open the website in your browser:
   - Simply double-click `index.html` or
   - Use a local server (recommended for testing):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Python 2
     python -m SimpleHTTPServer 8000
     
     # Using Node.js (with http-server)
     npx http-server
     ```
   - Then visit `http://localhost:8000` in your browser

## Deploying to GitHub Pages

### Option 1: Using GitHub Pages (Recommended)

1. **Push your code to GitHub**:
   ```bash
   git add .
   git commit -m "Initial commit: iCoder website"
   git push origin main
   ```

2. **Enable GitHub Pages**:
   - Go to your repository settings (GitHub → Settings → Pages)
   - Under "Source", select the branch where your code is (usually `main`)
   - Choose the root folder or `/docs` folder (depending on your setup)
   - Click Save

3. **Your site will be available at**:
   - `https://kmahima138-glitch.github.io/icoder/` (for project repository)
   - Or `https://kmahima138-glitch.github.io/` (if using username.github.io repository)

### Option 2: Custom Domain

If you have a custom domain:
1. Create a `CNAME` file in the root directory with your domain name
2. Configure your domain's DNS settings to point to GitHub Pages
3. Enable HTTPS in GitHub Pages settings

## Technologies Used

- **HTML5**: Semantic markup and modern HTML structure
- **CSS3**: Styling and responsive layout
- **Bootstrap 4.4.1**: Frontend framework for responsive design
- **JavaScript**: Interactivity and dynamic elements
- **jQuery 3.4.1**: JavaScript library (used by Bootstrap)
- **Popper.js**: Dependency for Bootstrap dropdowns and popovers

## Customization

### Changing Colors and Branding
- Edit the HTML files to change button colors, themes, and styling
- Modify the navbar background color in the `<nav>` elements
- Update the brand name from "iCoder" to your preferred name

### Adding New Pages
1. Create a new `.html` file in the root directory
2. Copy the navbar structure from an existing page
3. Update the navigation links in all files to include your new page
4. Deploy the changes

### Updating Content
- Edit the relevant HTML files to update text, images, and links
- Replace image files with your own images in the root directory
- Update form handlers in contact.html to process actual submissions

## Features Explained

### Homepage (index.html)
- Carousel slider with featured content
- Featured blog posts in card layout
- Login and Sign Up modals
- Responsive grid layout

### About Page (about.html)
- Company/platform history and story
- Multiple sections with images and text
- Responsive featurette layout

### Contact Page (contact.html)
- Contact form with various input types
- Email field, query selector, and checkboxes
- Textarea for detailed messages
- Submit button

### Tutorial Page (tutorial.html)
- Bootstrap component showcase
- Button variations and sizes
- Card components
- Alerts and badges
- Breadcrumb navigation

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

1. Optimize images before uploading
2. Minify CSS and JavaScript for production
3. Use CDN links (already included via Bootstrap, jQuery, Popper.js)
4. Enable compression on your server

## Future Enhancements

- Add a blog/article database
- Implement user authentication
- Add comments system
- Create admin dashboard
- Add email notification system
- Implement dark mode toggle
- Add social media integration
- Create API backend

## License

This project is based on the iCoderBootstrap by CodeWithHarry. Feel free to use, modify, and distribute as needed.

## Support

For issues, questions, or suggestions:
1. Check existing GitHub issues
2. Create a new issue with detailed description
3. Feel free to fork and submit pull requests

## Author

Original Template: CodeWithHarry (https://github.com/CodeWithHarry)
Customized by: kmahima138-glitch

---

**Happy Coding!** 🚀

For more information and updates, visit your live site at:
- GitHub Pages: https://kmahima138-glitch.github.io/icoder/
