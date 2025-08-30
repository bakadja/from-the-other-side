# From the Other Side 👻

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D%2016.0.0-brightgreen)](https://nodejs.org/)
[![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

A spooky web platform for sharing and documenting paranormal sightings from around the world. Built with vanilla JavaScript and Node.js, this application provides a haunting experience for ghost enthusiasts to submit, read, and explore supernatural encounters.

## 📖 Table of Contents

- [Features](#features)
- [Demo](#demo)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Technologies Used](#technologies-used)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## ✨ Features

### 🏠 Core Functionality
- **Interactive Sighting Submission**: User-friendly form for reporting paranormal encounters
- **Dynamic Sighting Gallery**: Browse and read supernatural stories with expandable cards
- **Real-time News Feed**: Live paranormal news updates using Server-Sent Events (SSE)
- **Static File Serving**: Custom built static file server for optimal performance

### 🛡️ Security & Data Management
- **Input Sanitization**: HTML sanitization to prevent XSS attacks
- **JSON Data Persistence**: File-based data storage with UUID generation
- **Event-Driven Architecture**: Real-time notifications for new sightings
- **Error Handling**: Comprehensive error management with custom 404 pages

### 🎨 User Experience
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox
- **Accessibility Features**: ARIA labels, semantic HTML, and keyboard navigation
- **Custom Theming**: Spooky dark theme with ghost-inspired design elements
- **Progressive Enhancement**: Works without JavaScript for core functionality

## 🚀 Installation

### Prerequisites
- Node.js (version 16.0.0 or higher)
- npm (comes with Node.js)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/bakadja/from-the-other-side.git
   cd from-the-other-side
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create data directory** (if not exists)
   ```bash
   mkdir -p data
   ```

4. **Initialize data file** (optional - creates empty array if file doesn't exist)
   ```bash
   echo '[]' > data/data.json
   ```

5. **Start the server**
   ```bash
   npm start
   ```

6. **Access the application**
   Open your browser and navigate to `http://localhost:8000`

## 🎯 Usage

### For Visitors
1. **Browse Sightings**: Visit the homepage or sightings page to read paranormal encounters
2. **Expand Stories**: Click "Read in full" on any sighting card to see the complete story
3. **Live News**: Check out the news page for real-time paranormal news updates

### For Contributors
1. **Submit a Sighting**: Navigate to the upload page (`/upload-sighting.html`)
2. **Fill the Form**: Provide title, location, date/time, and detailed description
3. **Submit**: Your sighting will be instantly available to other visitors

### API Usage
```javascript
// Fetch all sightings
const response = await fetch('/api');
const sightings = await response.json();

// Submit a new sighting
const newSighting = {
  title: "Ghostly Encounter",
  location: "London, UK",
  timeStamp: "1 January 2025 at 23:45",
  text: "I saw a mysterious figure..."
};

const response = await fetch('/api', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(newSighting)
});
```

## 📁 Project Structure

```
from-the-other-side/
├── 📁 data/
│   ├── data.json           # Sightings database
│   └── stories.js          # News feed stories
├── 📁 events/
│   └── sightingEvents.js   # Event emitter for sighting notifications
├── 📁 handlers/
│   └── routeHandlers.js    # HTTP request handlers
├── 📁 public/              # Static web assets
│   ├── 📁 images/
│   ├── index.html          # Homepage
│   ├── sightings.html      # Sightings gallery
│   ├── upload-sighting.html # Submission form
│   ├── news.html           # Live news feed
│   ├── 404.html            # Error page
│   ├── index.css           # Global styles
│   ├── index.js            # Main client script
│   ├── upload-sighting.js  # Form handling
│   └── news.js             # SSE client
├── 📁 utils/
│   ├── addNewSighting.js   # Database operations
│   ├── createAlert.js      # Notification system
│   ├── getData.js          # Data retrieval
│   ├── getContentType.js   # MIME type detection
│   ├── parseJSONBody.js    # Request parsing
│   ├── sanitizeInput.js    # Input sanitization
│   ├── sendResponse.js     # HTTP response helper
│   └── serveStatic.js      # Static file server
├── server.js               # Main server entry point
└── package.json            # Dependencies and scripts
```

## 🌐 API Endpoints

| Method | Endpoint    | Description                    | Response                 |
|--------|-------------|--------------------------------|--------------------------|
| GET    | `/api`      | Retrieve all sightings         | JSON array of sightings  |
| POST   | `/api`      | Submit a new sighting          | JSON of created sighting |
| GET    | `/api/news` | Server-Sent Events news stream | text/event-stream        |

### Request/Response Examples

**GET /api**
```json
[
  {
    "uuid": "a9f1c6e5-9383-4d12-b28d-734c9370f861",
    "location": "Exeter, UK",
    "timeStamp": "7 Jan 2025 at 09:30",
    "title": "The Phantom Warning",
    "text": "I was drifting through town..."
  }
]
```

**POST /api**
```json
// Request Body
{
  "location": "London, UK",
  "timeStamp": "1 January 2025 at 23:45",
  "title": "Mysterious Figure",
  "text": "I encountered something unexplainable..."
}

// Response
{
  "uuid": "generated-uuid-here",
  "location": "London, UK",
  "timeStamp": "1 January 2025 at 23:45", 
  "title": "Mysterious Figure",
  "text": "I encountered something unexplainable..."
}
```

## 🛠️ Technologies Used

- **Backend**: Node.js (ES Modules)
- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Data Storage**: JSON file-based persistence
- **Security**: sanitize-html library
- **UUID Generation**: uuid library
- **Real-time**: Server-Sent Events (SSE)
- **Styling**: CSS Grid, Flexbox, Custom Properties

## ⚙️ Configuration

### Environment Variables
The application runs on port 8000 by default. To change the port:

```javascript
// In server.js
const PORT = process.env.PORT || 8000;
```

### Data Storage
Sightings are stored in `data/data.json`. The file is automatically created if it doesn't exist.

### Content Security
Input sanitization is configured in `utils/sanitizeInput.js`:
- Allows only `<b>` tags
- Strips all other HTML
- Sanitizes all string inputs

## 🤝 Contributing

We welcome contributions from fellow ghost hunters! Here's how you can help:

### Getting Started
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

### Contribution Guidelines
- Follow the existing code style and structure
- Add comments for complex functionality
- Test your changes thoroughly
- Update documentation if needed
- Ensure accessibility standards are maintained

### Bug Reports
Please use GitHub Issues to report bugs. Include:
- Steps to reproduce
- Expected vs actual behavior
- Browser/Node.js version
- Screenshots if applicable

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Font**: [Frijole](https://fonts.google.com/specimen/Frijole) and [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts
- **Inspiration**: All the brave souls who share their paranormal encounters
- **Special Thanks**: To the ghost in the machine that occasionally helps debug our code

---

*"In the realm between the living and the dead, every story matters."* 👻

**Author**: Kevin Ngongang  
**Repository**: [from-the-other-side](https://github.com/ngongang/from-the-other-side)

