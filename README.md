# Invite Card Generator

A static single-page web application for creating personalized invitation cards for events. Built with vanilla HTML, CSS, and JavaScript - no frameworks required.

## Features

- **Two Input Fields**
  - Guest Name: The person receiving the invitation
  - Event Host: Who is hosting the event

- **Real-time Preview**: See your invite card update instantly as you type

- **Guest List Management**
  - Automatically saves guest names when downloading cards
  - View all guests in a dedicated panel
  - Load previous guest cards with one click
  - Export guest list as a text file (guest-list.txt)
  - Clear individual guests or all at once
  - Stores data locally in your browser

- **Beautiful Design**
  - Clean, elegant invite card layout
  - "You're Invited!" header
  - Prominently displayed guest name
  - "Hosted by" section for the event owner
  - Decorative borders and styling

- **Download Options**
  - Export as PNG or JPG
  - High-quality output with automatic file naming

- **Responsive Design**: Works seamlessly on desktop and mobile devices

- **Custom Background**: Supports custom background images or uses an attractive default gradient

## Usage

1. Open the application in your web browser
2. Enter the guest name in the first field
3. Enter the event host name in the second field
4. The invite card updates in real-time as you type
5. Click "Download PNG" or "Download JPG" to save your card
6. Guest names are automatically saved to your browser's local storage
7. View all saved guests in the "Guest List" panel on the right
8. Click "Export List" to download a text file with all guest names
9. Click "Load" on any guest to recreate their card

## Guest List Storage

The guest list is stored locally in your browser using localStorage. This means:

- ✅ **Works offline** - No internet connection required
- ✅ **Privacy** - Your guest data never leaves your computer
- ✅ **Fast** - Instant access to your guest list
- ⚠️ **Browser-specific** - Data is only accessible on the browser/device where you created it
- ⚠️ **Clearing browser data** - Guest list will be lost if you clear browser storage

If you need to access your guest list across multiple devices or share it with others, use the "Export List" button to download a text file.

## Customization

To use a custom background image:
- Place an image file named `Defult01.jpg` (or `.png`) in the root directory
- The app will automatically use it as the background

## Deployment

This project is configured for automatic deployment to GitHub Pages using GitHub Actions. The workflow file (`.github/workflows/static.yml`) handles the deployment process.

To deploy:
1. Push your changes to the `main` branch
2. GitHub Actions will automatically build and deploy to GitHub Pages
3. Access your site at `https://[username].github.io/[repository-name]`

## Technical Details

- Pure vanilla JavaScript (no frameworks or dependencies)
- HTML5 Canvas for rendering
- CSS Grid and Flexbox for responsive layout
- GitHub Actions workflow for CI/CD

## Browser Compatibility

Works in all modern browsers that support HTML5 Canvas:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

Open source and free to use.
