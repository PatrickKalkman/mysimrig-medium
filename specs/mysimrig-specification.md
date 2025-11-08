# MySimRig Website Specification
## Project Overview

**Project Name:** MySimRig Website Migration  
**Current Site:** https://www.mysimrig.nl/  
**Domain:** mysimrig.nl  
**Purpose:** Affiliate marketing website for sim racing hardware  
**Language:** Dutch  
**Target Audience:** Sim racing enthusiasts (from beginners to advanced)

### Project Goals
- Migrate from Wix to a static site generator for more flexibility and control
- Maintain existing design aesthetic (dark theme with teal accents)
- Enable easy content management through Markdown and VS Code
- Implement automated deployment via GitHub Actions
- Establish foundation for future growth and features

---

## Technical Stack

### Core Technologies
- **Static Site Generator:** Astro (latest stable version)
- **Styling Framework:** Tailwind CSS
- **Content Format:** Markdown with YAML frontmatter
- **Version Control:** GitHub
- **Container Runtime:** Docker
- **Reverse Proxy:** Traefik (existing setup on VPS)
- **CI/CD:** GitHub Actions

### Development Environment
- **Content Editing:** Visual Studio Code
- **Content Format:** Markdown files
- **Local Development:** Node.js + npm/pnpm
- **Image Storage:** GitHub repository (organized in structured folders)

---

## Architecture & Infrastructure

### Repository Structure
Single monorepo containing all code, content, and configuration:

```
mysimrig/
├── src/
│   ├── content/
│   │   ├── products/
│   │   │   ├── stuurwielen/
│   │   │   │   └── fanatec-csl-dd.md
│   │   │   ├── racestoelen/
│   │   │   │   └── playseat-challenge.md
│   │   │   ├── bundles/
│   │   │   └── [other-categories]/
│   │   └── blog/
│   │       ├── racingnews/
│   │       │   └── post-title.md
│   │       └── simracing/
│   │           └── post-title.md
│   ├── layouts/
│   ├── components/
│   ├── pages/
│   └── styles/
├── public/
│   ├── images/
│   │   ├── products/
│   │   │   ├── stuurwielen/
│   │   │   │   └── fanatec-csl-dd/
│   │   │   │       ├── hero.jpg
│   │   │   │       └── detail-1.jpg
│   │   │   └── [other-categories]/
│   │   ├── blog/
│   │   ├── hero/
│   │   └── categories/
│   └── favicon.ico
├── .github/
│   └── workflows/
│       └── deploy.yml
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── astro.config.mjs
├── tailwind.config.mjs
└── README.md
```

### Deployment Architecture

#### Docker Configuration
Build static site into a Docker image using nginx:alpine as base.

**Reference docker-compose.yml structure:**
```yaml
services:
  website:
    image: ghcr.io/[username]/mysimrig:latest
    container_name: mysimrig-website
    restart: unless-stopped
    networks:
      - web
    labels:
      - "traefik.enable=true"
      - "traefik.http.services.mysimrig-website.loadbalancer.server.port=80"
      - "traefik.http.routers.mysimrig-web.rule=Host(`mysimrig.nl`) || Host(`www.mysimrig.nl`)"
      - "traefik.http.routers.mysimrig-web.entrypoints=websecure"
      - "traefik.http.routers.mysimrig-web.tls.certresolver=letsencrypt"
      - "traefik.http.routers.mysimrig-web.service=mysimrig-website"
      # Redirect www to non-www
      - "traefik.http.middlewares.mysimrig-www-redirect.redirectregex.regex=^https://www\\.(.*)$$"
      - "traefik.http.middlewares.mysimrig-www-redirect.redirectregex.replacement=https://$$1"
      - "traefik.http.routers.mysimrig-web.middlewares=mysimrig-www-redirect"

networks:
  web:
    external: true
```

#### GitHub Actions Workflow
Trigger: Every push to `main` branch

**Workflow steps:**
1. Checkout code
2. Setup Node.js
3. Install dependencies
4. Build Astro site
5. Build Docker image
6. Push to GitHub Container Registry (ghcr.io)
7. SSH to VPS
8. Pull new image
9. Restart container via docker-compose

#### Environment Variables
Managed via GitHub Secrets for CI/CD and local `.env` files for development.

**Required variables:**
- `GOOGLE_ANALYTICS_ID` - Google Analytics tracking ID
- `CONTACT_FORM_API_KEY` - API key for form service (Formspree/Web3Forms)
- `SITE_URL` - Production URL (https://mysimrig.nl)
- Additional Impact affiliate tracking parameters (if needed)

---

## Design & Branding

### Color Scheme
- **Background:** Black (#000000)
- **Primary Text:** White (#FFFFFF)
- **Accent/Highlight:** Teal (#00e8da)
- **Secondary elements:** Shades of gray for borders, hover states

### Typography
- **Font Family:** Modern, clean sans-serif (e.g., Inter, Open Sans, or similar from Google Fonts)
- Ensure proper hierarchy with heading sizes (H1-H6)
- Readable body text size (16px base)

### Logo & Branding Assets
- **Logo:** Teal chevron/arrow design (provided: `6a070d_5a46443bc3764132a18099cdda02d9bf_mv2.avif`)
- **Favicon:** Generate from logo
- Product images: Sourced from manufacturers/partners
- Category images: To be provided

### Responsive Design
- **Mobile-first approach**
- Breakpoints: mobile (< 640px), tablet (640-1024px), desktop (> 1024px)
- Touch-friendly navigation and buttons on mobile
- Optimized image sizes for different viewports

---

## Site Structure & Navigation

### Main Navigation
```
Logo | Welkom | Sim-Sturen & Rigs | Race Ready Blog | Over ons
```

**Navigation items:**
1. **Welkom** - Homepage
2. **Sim-Sturen & Rigs** - Products landing/category page
3. **Race Ready Blog** - Blog overview (styled in teal)
4. **Over ons** - About page

### Blog Sub-Navigation
When on blog pages, show category filters:
```
All Posts | simracing blog | RacingNews
```

### Site Pages

#### Static Pages
1. **Homepage (Welkom)** - `/`
2. **About (Over ons)** - `/over-ons/`
3. **Contact** - `/contact/`
4. **Privacy Policy** - `/privacy/`
5. **Cookie Policy** - `/cookies/`
6. **Terms of Service** - `/algemene-voorwaarden/`
7. **Affiliate Disclosure** - `/affiliate-disclaimer/`
8. **404 Error Page** - `/404.html`

#### Product Pages Structure
- **Products Landing** - `/sim-sturen-rigs/` (featured/special products)
- **Category Pages** - `/sim-sturen-rigs/[category]/` (e.g., `/sim-sturen-rigs/stuurwielen/`)
- **Individual Products** - `/sim-sturen-rigs/[category]/[product-slug]/`

**Product Categories:**
- Stuurwielen (Steering Wheels)
- Racestoelen (Racing Seats)
- Bundles
- Pedalen (Pedals)
- [Additional categories can be added easily]

#### Blog Structure
- **Blog Overview** - `/blog/` (all posts)
- **Category Pages** - `/blog/[category]/` (e.g., `/blog/racingnews/`)
- **Individual Posts** - `/blog/[category]/[post-slug]/`

**Blog Categories:**
- RacingNews
- simracing blog
- [Additional categories can be added via tags/frontmatter]

---

## Content Management

### Content Editing Workflow
1. Content creator edits Markdown files in VS Code
2. Commits changes to GitHub repository
3. GitHub Actions automatically builds and deploys
4. Changes live within minutes

### Product Content Schema

**Frontmatter structure for product Markdown files:**
```yaml
---
title: "Fanatec CSL DD"
brand: "Fanatec"
category: "stuurwielen"
price: 299.99
currency: "EUR"
affiliateLink: "https://impact.link/..."
rating: 4.5
image: "/images/products/stuurwielen/fanatec-csl-dd/hero.jpg"
images:
  - "/images/products/stuurwielen/fanatec-csl-dd/detail-1.jpg"
  - "/images/products/stuurwielen/fanatec-csl-dd/detail-2.jpg"
featured: false  # Set to true for homepage featured section
pros:
  - "Excellent force feedback"
  - "Great value for money"
  - "Easy to set up"
cons:
  - "Requires additional purchase of wheel rim"
  - "Limited button box compared to competitors"
specs:
  compatibility: "PC, PlayStation"
  forceFeedback: "5 Nm (upgradable to 8 Nm)"
  connectivity: "USB"
  wheelDiameter: "Compatible with various rims"
excerpt: "Short description for listings and SEO"
---

# Main product content goes here in Markdown format

## Description
Detailed product description...

## Specifications
More detailed specs...

## Conclusion
Final thoughts and recommendation...
```

**Flexible Schema:** Additional fields can be added to frontmatter as needed without code changes.

### Blog Post Content Schema

**Frontmatter structure for blog Markdown files:**
```yaml
---
title: "Exciting F1 2025 Season Preview"
date: 2025-10-19
author: "[Son's Name]"
category: "racingnews"  # or "simracing"
tags: 
  - "f1"
  - "formula1"
  - "racing"
  - "2025season"
image: "/images/blog/f1-2025-preview.jpg"
excerpt: "A comprehensive preview of what to expect in the 2025 F1 season"
featured: false  # For potential future featured posts section
---

# Blog post content in Markdown

Your engaging blog content here...
```

### Affiliate Link Management
- **Network:** Impact (combines multiple affiliate programs)
- **Implementation:** Manual insertion of affiliate links in product frontmatter
- **Tracking:** Handled by Impact platform
- Content creator responsible for updating and maintaining affiliate links

### Image Management
- **Storage:** GitHub repository under `/public/images/`
- **Organization:** Structured folders by content type and category
- **Format:** Standard web formats (JPG, PNG, WebP, AVIF)
- **Optimization:** Manual for v1 (content creator responsible for appropriate sizes)
- **Best Practices:** 
  - Use descriptive filenames
  - Include alt text in Markdown: `![Alt text](image-path.jpg)`
  - Recommended max width: 1920px for hero images, 800px for product images

---

## Features & Functionality

### Homepage Features

**Hero Section:**
- Rotating image carousel with 3-5 hero images
- Main headline: "Maak jouw ultieme sim-setup, van instap tot high-end"
- Subheadline: "Van betaalbare wielen tot professionele direct-drive systemen—MySimRig helpt je bij elke stap."
- Smooth transitions between images
- Mobile-responsive (single column on mobile)

**Featured Products Section:**
- Display 3-6 products marked with `featured: true`
- Grid layout (3 columns desktop, 2 tablet, 1 mobile)
- Each card shows:
  - Product image
  - Title
  - Brand
  - Price
  - Star rating
  - "Bekijk product" button with affiliate link

**Latest Blog Posts:**
- Display 3 most recent blog posts
- Card layout with:
  - Featured image
  - Title
  - Excerpt (first 150 characters)
  - Category badge
  - Date
  - "Lees meer" link

**Categories Overview:**
- Visual grid of main product categories
- Category image with overlay
- Category name
- Link to category page

### Product Features

**Product Landing Page (/sim-sturen-rigs/):**
- Hero section with overview
- Grid of special/featured products
- Links to all category pages

**Category Pages:**
- Category description
- Grid of all products in category (no pagination initially)
- Each product card displays: image, title, brand, price, rating, excerpt
- No filtering/sorting in v1 (defer to v2)

**Individual Product Pages:**
- Large product image with gallery (if multiple images)
- Product title and brand
- Price and affiliate "Koop nu" button (prominent, in teal)
- Star rating
- Pros/Cons list (styled clearly)
- Detailed description (from Markdown content)
- Specifications table
- Breadcrumb navigation
- Schema.org structured data for SEO (Product type)
- No related products section in v1

### Blog Features

**Blog Overview Page (/blog/):**
- List/grid of all blog posts
- Category filter buttons: All Posts | simracing blog | RacingNews
- Client-side filtering via JavaScript (no page reload)
- Each post card: image, title, date, category, excerpt
- All posts shown initially (no pagination)

**Category Pages:**
- Filtered view of posts by category
- Same layout as overview page

**Individual Blog Posts:**
- Featured image
- Title, date, author, category tags
- Full blog content (rendered Markdown)
- Social sharing links (minimal - just links to socials in footer/header)
- Breadcrumb navigation
- Schema.org Article structured data

**RSS Feed:**
- Automatic RSS feed generation at `/rss.xml`
- Includes all blog posts with full content
- Proper RSS 2.0 format

### Forms & Interaction

**Contact Form:**
- Simple contact form on `/contact/` page
- Fields: Name, Email, Message
- Submit via third-party service (Formspree or Web3Forms)
- Success/error messages
- No backend required

**Social Media:**
- Links to son's social media profiles in footer/header
- No social sharing buttons on content (minimal approach for v1)

### Analytics & Tracking

**Google Analytics:**
- GA4 implementation
- Track page views, user behavior
- Custom events for affiliate link clicks (optional)
- Configured via environment variable

**Impact Affiliate Tracking:**
- Handled via affiliate links
- No additional site-side tracking needed beyond links

---

## SEO & Performance

### SEO Requirements (Basics for v1)

**Meta Tags:**
- Unique title tags for every page (max 60 characters)
- Meta descriptions (max 160 characters)
- Open Graph tags for social sharing
- Twitter Card tags
- Canonical URLs

**Technical SEO:**
- Automatic sitemap.xml generation
- robots.txt file
- Clean, semantic URLs (no special characters)
- Proper heading hierarchy (H1 → H2 → H3)
- Image alt text (content creator responsibility)
- Internal linking structure

**Structured Data (Schema.org):**
- Website schema
- Product schema for product pages
- Article schema for blog posts
- BreadcrumbList schema

**Performance Targets:**
- Follow modern best practices
- No specific Lighthouse score targets for v1
- Lazy loading images considered for v2
- No automatic image optimization in v1

### Accessibility

**Basic Accessibility:**
- Semantic HTML5 elements
- Proper heading structure
- Alt text for all images
- Sufficient color contrast (white on black meets WCAG standards)
- Keyboard navigation for all interactive elements
- No strict WCAG compliance required, but follow best practices

**Note:** While target audience may not include many disabled users, basic accessibility improves SEO and is modern web development best practice.

---

## Browser Support

**Target Browsers:**
- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Edge (latest 2 versions)
- Mobile Safari (iOS latest 2 versions)
- Chrome Mobile (Android latest 2 versions)

**No support required for:**
- Internet Explorer 11
- Legacy browsers

---

## Legal & Compliance Pages

**Required Legal Pages:**

1. **Privacy Policy** (`/privacy/`)
   - Data collection disclosure
   - Google Analytics usage
   - Cookie usage
   - Contact information
   - GDPR compliance (for EU visitors)

2. **Cookie Policy** (`/cookies/`)
   - Types of cookies used
   - Purpose of cookies
   - How to disable cookies

3. **Affiliate Disclosure** (`/affiliate-disclaimer/`)
   - Disclosure that site contains affiliate links
   - Explanation that commissions may be earned
   - Statement about honest reviews

4. **Terms of Service** (`/algemene-voorwaarden/`)
   - Site usage terms
   - Disclaimer of warranties
   - Limitation of liability

**Cookie Consent:**
- Simple cookie consent banner on first visit
- Accept button
- Link to cookie policy

---

## Migration Strategy

### Content Migration from Wix

**Approach:**
1. Attempt simple export from Wix (if available)
2. Manual content migration for remaining content
3. Copy/paste text content into Markdown files
4. Download and reorganize images
5. Recreate structure in new site

**Migration Priority:**
1. Static pages (About, Contact)
2. Existing product pages
3. Blog posts
4. Legal pages (update as needed for new platform)

**Content Creator Responsibility:**
- Manual content entry/formatting
- Image organization
- Affiliate link insertion
- Content review and updates during migration

### URL Structure
- **New URL structure** - no need to preserve old Wix URLs
- No redirect mapping required (site is relatively new)
- Clean slate for SEO-friendly URLs

---

## Future Enhancements (v2 and Beyond)

Features explicitly deferred to future versions:

1. **Product Filtering & Sorting:**
   - Client-side filtering by brand, price range, rating
   - Sort by price, rating, newest

2. **Pagination:**
   - For blog posts and product category pages
   - When content volume justifies it

3. **Related Products:**
   - Automatic or manual related products on product pages

4. **Advanced Image Optimization:**
   - Automatic WebP/AVIF conversion
   - Responsive images with srcset
   - Lazy loading

5. **Multi-language Support:**
   - English version
   - Language switcher
   - i18n routing

6. **Enhanced Interactive Features:**
   - Newsletter signup
   - User comments on blog posts
   - Site search functionality
   - Product comparison tool

7. **Performance Optimizations:**
   - Advanced caching strategies
   - CDN integration for images

8. **Advanced Analytics:**
   - Heat mapping
   - Conversion funnel tracking

---

## Documentation Requirements

### README.md Contents

**Must include:**

1. **Project Overview**
   - What the project is
   - Tech stack summary

2. **Setup Instructions**
   - Prerequisites (Node.js version, etc.)
   - Clone repository
   - Install dependencies
   - Environment variables setup
   - Run locally

3. **Content Management Guide**
   - How to add a new product
   - How to add a blog post
   - How to update images
   - Frontmatter field descriptions
   - Markdown formatting tips

4. **Deployment**
   - How deployment works (automatic on push to main)
   - How to check deployment status
   - Manual deployment if needed

5. **Troubleshooting**
   - Common issues and solutions
   - Where to get help

6. **Project Structure**
   - Explanation of folder organization

---

## Development Guidelines

### Code Quality
- Use TypeScript where beneficial (Astro supports it)
- Consistent code formatting (Prettier)
- ESLint for code quality
- Component-based architecture
- Clear comments for complex logic

### Astro Best Practices
- Use Content Collections for products and blog posts
- Leverage Astro's built-in optimizations
- Minimize client-side JavaScript
- Use Astro components for reusable UI elements
- Follow Astro's routing conventions

### Tailwind CSS Guidelines
- Use utility classes consistently
- Extract common patterns into components when needed
- Follow mobile-first approach
- Use Tailwind's configuration for custom colors (teal accent)

### Git Workflow
- Main branch is production
- Feature branches for larger changes (optional)
- Clear commit messages
- Squash commits when merging (optional)

---

## Testing & Quality Assurance

### Pre-Launch Checklist

**Functionality:**
- [ ] All pages load correctly
- [ ] Navigation works on all pages
- [ ] Forms submit successfully
- [ ] Affiliate links work and track properly
- [ ] Images load on all pages
- [ ] Blog category filtering works
- [ ] RSS feed validates

**SEO:**
- [ ] Sitemap.xml generates and is accessible
- [ ] Robots.txt is correct
- [ ] All pages have unique meta titles and descriptions
- [ ] Structured data validates (use Google's Rich Results Test)
- [ ] Open Graph tags present and correct

**Design:**
- [ ] Responsive on mobile, tablet, desktop
- [ ] Dark theme with teal accents consistent throughout
- [ ] Typography is readable
- [ ] Images display correctly at all sizes
- [ ] No broken layouts

**Performance:**
- [ ] Pages load within acceptable time
- [ ] No console errors
- [ ] Images are appropriately sized

**Analytics:**
- [ ] Google Analytics tracking code present
- [ ] Page views recording in GA dashboard

**Deployment:**
- [ ] Docker image builds successfully
- [ ] Container runs on VPS
- [ ] Traefik routing works
- [ ] SSL certificate issued
- [ ] www redirects to non-www

---

## Success Criteria

**Project will be considered successful when:**

1. Site is live at mysimrig.nl with SSL
2. All existing Wix content has been migrated
3. Son can successfully add new products and blog posts via Markdown
4. Automated deployment pipeline works reliably
5. SEO basics are implemented (sitemap, meta tags, structured data)
6. Contact form is functional
7. Google Analytics is tracking visitors
8. Site is fully responsive and performs well
9. Documentation allows son to manage content independently

---

## Project Timeline (Estimated)

**Phase 1: Setup & Infrastructure (1-2 days)**
- Initialize Astro project
- Configure Tailwind CSS
- Set up repository structure
- Create Docker configuration
- Configure GitHub Actions workflow

**Phase 2: Design & Layout (2-3 days)**
- Implement dark theme with Tailwind
- Create header/footer components
- Build page layouts
- Implement responsive navigation
- Style hero section with carousel

**Phase 3: Core Features (3-4 days)**
- Set up Content Collections
- Build product pages and templates
- Build blog functionality
- Implement category pages
- Create homepage sections

**Phase 4: SEO & Enhancement (1-2 days)**
- Implement meta tags
- Add structured data
- Generate sitemap
- Set up RSS feed
- Configure analytics

**Phase 5: Forms & Legal (1 day)**
- Contact form integration
- Create legal pages
- Cookie consent banner

**Phase 6: Testing & Deployment (1-2 days)**
- Test all functionality
- Fix responsive issues
- Deploy to production
- Verify Traefik configuration
- Test deployment pipeline

**Phase 7: Content Migration (2-3 days)**
- Export from Wix (if possible)
- Migrate content to Markdown
- Organize images
- Update affiliate links
- Review and quality check

**Phase 8: Documentation (1 day)**
- Write comprehensive README
- Document content workflow
- Create troubleshooting guide

**Total Estimated Time: 12-18 days** (can be parallelized in parts)

---

## Support & Maintenance

**Ongoing Maintenance:**
- Content updates handled by son via Markdown
- GitHub Actions handles automatic deployment
- Monitor analytics for issues
- Update dependencies periodically
- Backup strategy: Git repository serves as backup

**Future Development:**
- Features from "Future Enhancements" section added incrementally
- Architecture designed to accommodate growth

---

## Appendix

### Technology Versions (as of October 2025)
- Node.js: LTS version (20.x or later)
- Astro: Latest stable (4.x or later)
- Tailwind CSS: Latest stable (3.x or later)
- Docker: Latest stable

### Useful Resources
- Astro Documentation: https://docs.astro.build
- Tailwind CSS Documentation: https://tailwindcss.com/docs
- Impact Affiliate Platform: [Add URL if available]
- Formspree/Web3Forms Documentation: [Add chosen service]

### Contact Information
- **Developer:** [Your name/contact]
- **Content Owner:** [Son's name/contact]
- **Domain Registrar:** [Registrar information]
- **VPS Provider:** [Provider information]

---

## Document Version
- **Version:** 1.0
- **Date:** October 19, 2025
- **Status:** Final Specification
- **Next Review:** After v1 launch

---

**End of Specification Document**
