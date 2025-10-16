# College Assistant Chatbot

A modern, responsive web application that helps students, faculty, and staff find classroom locations, faculty information, and generate department-wise timetables dynamically.

## Features

### 🎯 Core Functionality
- **Classroom Location Finder**: Instantly locate any classroom by its code
- **Faculty Information**: Department-wise faculty listings with contact details
- **Dynamic Timetable Generator**: Generate fresh timetables for any department
- **Interactive Chat Interface**: User-friendly conversational UI

### 🎨 Design Features
- **Modern UI/UX**: Clean, professional design with gradient backgrounds
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Real-time Chat**: Smooth animations and typing indicators
- **Quick Actions**: One-click buttons for common queries

### 📱 User Experience
- **Friendly Interface**: Clear, simple language for students
- **Visual Organization**: Well-structured tables and information display
- **Instant Responses**: Fast, accurate information delivery
- **Mobile Optimized**: Touch-friendly interface for mobile users

## Classroom Location Rules

| Block | Prefix | Example |
|-------|--------|---------|
| AS BLOCK | EW | EW201, EW202 |
| IB BLOCK | WW | WW101, WW102 |
| SUNFLOWER (SF) BLOCK | SF | SF301, SF302 |
| MECHANICAL BLOCK | ME | ME401, ME402 |
| RESEARCH PARK BLOCK | AE | AE501, AE502 |

## Department Codes

- **AIDS**: Artificial Intelligence & Data Science
- **CSE**: Computer Science & Engineering
- **ECE**: Electronics & Communication Engineering
- **MECH**: Mechanical Engineering
- **AE**: Aeronautical Engineering
- **IT**: Information Technology

## Usage Examples

### Classroom Location
```
User: "Where is EW201?"
Bot: "EW201 is in AS BLOCK."
```

### Faculty Information
```
User: "Show AIDS faculty"
Bot: [Displays complete faculty table with names, designations, and phone numbers]
```

### Timetable Generation
```
User: "Generate CSE timetable"
Bot: [Generates a fresh weekly timetable with subjects, faculty, and classrooms]
```
![Uploading Screenshot 2025-10-06 at 3.35.52 PM.png…]()

## Technical Features

- **Phone Number Randomization**: Generates random 7-digit numbers starting with 3XXX
- **Dynamic Content**: Fresh timetables generated on each request
- **Smart Parsing**: Understands various query formats
- **Error Handling**: Graceful handling of invalid inputs

## File Structure

```
├── index.html          # Main HTML structure
├── styles.css          # Modern CSS styling
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

## Getting Started

1. Open `index.html` in a web browser
2. Start chatting with the assistant
3. Use quick action buttons for common queries
4. Ask questions about classrooms, faculty, or timetables

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Features in Detail

### Classroom Location System
- Automatically detects classroom codes (EW, WW, SF, ME, AE)
- Provides instant block location information
- Handles invalid classroom codes gracefully

### Faculty Management
- Complete department-wise faculty listings
- Randomized phone numbers for privacy
- Professional table formatting
- Responsive design for all screen sizes

### Timetable Generation
- Dynamic timetable creation
- Random subject and faculty assignment
- Classroom mapping
- Weekly schedule format
- Mobile-optimized table display

## Customization

The chatbot can be easily customized by:
- Modifying the JSON data in `script.js`
- Updating classroom mapping rules
- Adding new departments or faculty
- Changing the UI theme in `styles.css`

## Support

For any issues or questions, the chatbot provides helpful guidance and examples to users.
