# UCNow - Crime Reporting & Analysis Platform

**UCNow** is a comprehensive web application designed to provide real-time crime reporting and analysis across New York City's five boroughs. The platform empowers communities to stay informed about crime patterns, submit user-generated reports, and engage in meaningful discussions about public safety.

## Overview

UCNow combines official crime statistics with community-sourced reports to create a comprehensive view of crime in New York City. Users can search through official crime data, visualize trends, submit their own reports, and engage with the community through comments and discussions. Administrators can manage user reports, moderate content, and analyze crime patterns.

## Key Features

### For All Users

- **Advanced Crime Search**: Search through official crime data by borough, offense type, date, and location
- **Interactive Trend Visualization**: Explore crime trends through dynamic charts and graphs with filtering options by borough, month, and offense type
- **User-Generated Reports**: Submit detailed crime reports including offense type, location, description, and suspect information
- **Community Engagement**: Comment on crime reports and participate in community discussions
- **Report Flagging System**: Flag inaccurate or fraudulent reports to help maintain data quality
- **Public Feed**: Browse approved user-submitted crime reports in a social media-style feed

### For Registered Users

- **Secure Authentication**: User registration and login with session management
- **User Profiles**: Manage your account and view your submission history
- **Report Submission**: Submit detailed crime reports with validation
- **Comment Threading**: Engage in threaded discussions on crime reports
- **Content Moderation**: Flag inappropriate or inaccurate content

### For Administrators

- **Admin Dashboard**: Comprehensive admin panel for managing the platform
- **Report Moderation**: Review, approve, or reject user-submitted reports (Pending/Approved/Rejected status)
- **User Management**: Manage user accounts, ban users, or grant admin privileges
- **Analytics**: View flagged reports and analyze community feedback
- **Content Review**: Access detailed information about flagged reports and user complaints

## Technology Stack

- **Backend**: Node.js with Express.js
- **Database**: MongoDB
- **View Engine**: Handlebars (Express-Handlebars)
- **Authentication**: Express-Session with cookie-based sessions
- **Security**: XSS protection, input validation, bcryptjs for password hashing
- **Frontend**: Vanilla JavaScript, CSS3, HTML5
- **Data Visualization**: Chart.js for interactive charts
- **HTTP Client**: Axios for API requests

## Prerequisites

Before running the application, ensure you have the following installed:

- **Node.js** (v14 or higher)
- **MongoDB** (local installation or MongoDB Atlas connection string)
- **npm** (comes with Node.js)

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/YuvanRen/UCNow.git
   cd UCNow
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure MongoDB connection**
   - Update the MongoDB connection string in `config/mongoConnection.js`
   - Ensure MongoDB is running locally or provide a valid connection string

4. **Start the application**
   ```bash
   npm start
   ```

5. **Access the application**
   - Open your browser and navigate to `http://localhost:3000`
   - The application will automatically seed the database with initial crime data and user accounts on startup

## Usage

### Getting Started

1. **Browse Public Content**: Visit the home page to explore official crime data and trends
2. **Search Crimes**: Use the search functionality to find specific crimes by borough, offense type, or date
3. **View Trends**: Navigate to the trends page to visualize crime patterns with interactive charts
4. **Register/Login**: Create an account to unlock full features including report submission and commenting

### Submitting a Report

1. Log in to your account
2. Navigate to the "Report" page
3. Fill out the report form with:
   - Offense type (ROBBERY, BURGLARY, ASSAULT, etc.)
   - Borough (Manhattan, Brooklyn, Queens, The Bronx, Staten Island)
   - Date and time of incident
   - Location details
   - Description of the incident
   - Suspect description (optional)
4. Submit the report (it will be reviewed by administrators)

### Admin Features

Default admin credentials:
- **Username**: `admin1`
- **Password**: `Pass@123`

Additional test account:
- **Username**: `user2`
- **Password**: `testPassword!123`

Admin users can:
- Review pending reports and approve/reject them
- View flagged reports and user complaints
- Manage user accounts (ban users, grant admin privileges)
- Access comprehensive analytics and reporting tools

## Project Structure

```
UCNow/
├── app.js                 # Main application entry point
├── config/
│   └── mongoConnection.js # MongoDB connection configuration
├── data/                  # Database access layer
│   ├── comments.js        # Comment data operations
│   ├── flags.js           # Flag data operations
│   ├── officialCrimes.js  # Official crime data operations
│   ├── userReports.js     # User report data operations
│   └── users.js           # User data operations
├── public/                # Static assets
│   ├── css/               # Stylesheets
│   └── js/                # Client-side JavaScript
├── routes/                # Express route handlers
│   ├── adminRoutes.js     # Admin panel routes
│   ├── commentRoutes.js   # Comment functionality routes
│   ├── flagRoutes.js     # Flagging system routes
│   ├── loginRoutes.js     # Authentication routes
│   ├── registerRoutes.js # Registration routes
│   ├── reportRoutes.js    # Report submission routes
│   ├── searchRoutes.js    # Search functionality routes
│   ├── userReportRoutes.js # User report feed routes
│   └── userRoutes.js      # User management routes
├── seed/                  # Database seeding scripts
│   ├── loadCrimeData.js   # Crime data seeding
│   └── userSeed.js        # User account seeding
├── validations/           # Input validation functions
│   ├── commentValidation.js
│   ├── flagValidation.js
│   ├── reportValidation.js
│   ├── stringValidation.js
│   └── userValidation.js
└── views/                 # Handlebars templates
    ├── layouts/
    │   └── main.handlebars # Main layout template
    ├── partials/
    │   ├── commentThread.handlebars
    │   └── header.handlebars
    └── [various view templates]
```

## Security Features

- **XSS Protection**: Input sanitization to prevent cross-site scripting attacks
- **Session Management**: Secure session handling with cookie-based authentication
- **Input Validation**: Comprehensive validation for all user inputs
- **Password Hashing**: Bcryptjs for secure password storage
- **Route Protection**: Middleware-based authentication and authorization
- **Content Moderation**: Flagging system for community-driven content quality control

## Database Collections

The application uses the following MongoDB collections:

- **officialCrimes**: Pre-populated official crime statistics
- **userReports**: User-submitted crime reports with status tracking
- **users**: User accounts with authentication information
- **comments**: User comments on crime reports
- **flags**: Flags/reports on inaccurate or fraudulent content

## Features in Detail

### Crime Search
- Filter by borough (Manhattan, Brooklyn, Queens, The Bronx, Staten Island)
- Search by offense type
- Filter by date range
- View detailed crime information

### Trend Visualization
- Interactive charts powered by Chart.js
- Filter by borough, month, and offense type
- Dynamic data visualization
- Real-time chart updates

### Report Feed
- Social media-style feed of approved user reports
- Real-time comment loading
- Flag/unflag functionality
- Status indicators (Pending/Approved/Rejected)

### Admin Dashboard
- Tabbed interface for pending, approved, and rejected reports
- User management tools
- Flag review system
- Bulk actions for report moderation

## Contributing

This is a CS546 Final Project. For contributions or questions, please open an issue or contact the repository maintainers.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Authors

**CS546 Group 36**
- Yuvan Rengifo
- James Barbi
- Ethan Jinks
- Maxim Bobkov


---

## Automatic Database Seeding

The application automatically seeds the database when you start the server:
- Official crime data is loaded from seed files
- Default user accounts are created
- No manual seeding required - just run `npm start`!


