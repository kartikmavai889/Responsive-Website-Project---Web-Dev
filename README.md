### Responsive-Website-Project---Web-Dev
A fully structured, responsive web interface using HTML5 &amp; CSS3,demonstrating real-world layout, semantic structure, and visual design.

## PayFlex -- Fintech Landing Page
# Theme

PayFlex is a modern fintech-themed landing page concept for a business payment platform. It uses a clean white and light-blue interface, blue accent colours, simple cards, and clear calls to action to communicate secure and convenient digital payments.

## Short Description

This project is a responsive, single-page website built with **HTML5 and CSS3**. It introduces the PayFlex payment platform, highlights its features, explains the basic user journey, presents a sample analytics dashboard, and compares two pricing plans.

## Sections Implemented

1.  **Navigation Bar** -- Displays the PayFlex logo, section links, and a "Get Started" button. The header stays at the top while scrolling.
2.  **Hero Section** -- Introduces the service with the headline "Smart Payments. Simplified.", a short description, two call-to-action links, and a business-team                         image.
3.  **Payment Partners** -- Shows text-based representations of Visa, Mastercard, AMEX, and PayPal.
4.  **Features** -- Presents three feature cards: Secure Transactions, API Integration, and Mobile App.
6.  **How It Works** -- Explains the three-step process: Sign Up, Connect Accounts, and Start Transacting.
7.  **Analytics** -- Displays sample revenue and transaction figures with a simple CSS bar chart, alongside explanatory text.
8.  **Pricing** -- Compares Basic (free) and Pro (\$29/month) sample plans.
9.  **Footer / Contact** -- Shows the PayFlex name, tagline, and copyright notice.

## Responsive Breakpoints
The stylesheet contains two CSS media-query breakpoints:

-   **Tablet: `max-width: 900px`** -- Allows the navigation to wrap, reduces navigation gaps and hero heading size, and lets feature cards wrap into multiple rows.
-   **Mobile: `max-width: 600px`** -- Stacks the navigation, hero content, analytics content, feature cards, process cards, and  pricing cards vertically. Partner                                       labels can wrap, and section headings become smaller.
The base styles apply above these breakpoints. No separate breakpoint is defined for a specific desktop width.

## Main Layout Techniques

-   **Flexbox** is the main layout method. It is used for the navigation bar, hero section, partner row, feature cards, process steps,  analytics area, pricing        cards, and chart bars.
-   **Percentage-based widths** (for example, `50%`, `45%`, and 3.33%`) help size columns and cards on larger screens; mobile media queries change important           sections to full width.
-   **CSS media queries** adapt the layout for tablet and mobile screen sizes.
-   **Card-based design** uses padding, rounded corners, borders, and subtle box shadows to separate content.
-   **Sticky positioning** keeps the header visible at the top of the page.
-   **Hover transitions and transforms** add small visual effects to buttons, cards, bars, and the hero image.
-   **Smooth scrolling** is enabled for in-page navigation.
-   **CSS gradients** are used in the How It Works background and analytics chart bars.

## Technologies Used

-   HTML5
-   CSS3 (Flexbox, media queries, transitions, gradients, and box shadows)
-   External Unsplash image URL for the hero image

## How to Run Locally

1.  Download or copy `index.html` and `style.css` into one folder.
2.  Save this README as `README.md` in the same folder (optional, but useful for project documentation).
3.  Open the folder in Visual Studio Code, or use File Explorer.
4.  Open `index.html` directly in a web browser (double-click it), or right-click the file in VS Code and choose **Open with Live Server** if that extension is         installed.
5.  Make sure you have an internet connection if you want the externally hosted Unsplash hero image to load.

No build tools, package installation, or local server are required for
the basic local preview.

