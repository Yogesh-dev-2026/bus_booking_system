# BusGo – Bus Booking System

BusGo is a web-based bus booking application built using Python and Flask. Users can search for bus routes, select seats, enter passenger details, and book tickets. Administrators can manage buses, schedules, and bookings through an admin panel.

## Tech Stack

- **Backend:** Python 3, Flask
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript

## Features

### User Features
- User registration, login, and logout
- Password hashing for secure password storage
- Search buses by route and travel date
- View available seats and live seats-left count
- Select seats with already-booked seats blocked
- View live total ticket price
- Enter passenger details and book tickets
- View and cancel bookings through the My Bookings page

### Admin Features
- Admin dashboard
- Add and manage buses
- Manage bus schedules
- View all bookings
- Cancel bookings
- Custom 404 error page


## Screenshots

### User Interface (Version-1)

**Home Page**

[![Home Page](screenshots/home.png)](screenshots/home.png)

**User Home Page**

[![User Home](screenshots/user_home.png)](screenshots/user_home.png)

**Seat Selection**

[![Seat Selection](screenshots/user_seat_selection.png)](screenshots/user_seat_selection.png)

**User Bookings**

[![User Bookings](screenshots/user_bookings.png)](screenshots/user_bookings.png)

### Admin Panel

**Admin Login**

[![Admin Login](screenshots/Admin.png)](screenshots/Admin.png)

**Admin Dashboard**

[![Admin Dashboard](screenshots/admin-dashboard.png)](screenshots/admin-dashboard.png)

**Manage Buses**

[![Manage Buses](screenshots/admin_buses.png)](screenshots/admin_buses.png)

**Manage Schedules**

[![Manage Schedules](screenshots/Admin_schedules.png)](screenshots/Admin_schedules.png)

**Manage Bookings**

[![Manage Bookings](screenshots/Admin_bookings.png)](screenshots/Admin_bookings.png)

**All Bookings**

[![All Bookings](screenshots/Admin_all_bookings.png)](screenshots/Admin_all_bookings.png)


### Version 2: Redesigned UI

#### User Interface (Version 2)

**Home Page**

[![User Home](screenshots/v2/user-home.png)](screenshots/v2/user-home.png)

**Search Buses**

[![User Search](screenshots/v2/user-search.png)](screenshots/v2/user-search.png)

**Search Results**

[![Search Results](screenshots/v2/search-results.png)](screenshots/v2/search-results.png)

**Seat Selection**

[![Seat Selection](screenshots/v2/seats.png)](screenshots/v2/seats.png)

**My Bookings**

[![My Bookings](screenshots/v2/my-bookings.png)](screenshots/v2/my-bookings.png)

**User Bookings**

[![User Bookings](screenshots/v2/user-bookings.png)](screenshots/v2/user-bookings.png)


#### Admin Panel (Version 2)

**Admin Home Page**

[![Admin Home](screenshots/v2/admin-home.png)](screenshots/v2/admin-home.png)

**Admin Dashboard**

[![Admin Dashboard](screenshots/v2/admin-dashboard.png)](screenshots/v2/admin-dashboard.png)

**Manage Buses**

[![Manage Buses](screenshots/v2/admin-buses.png)](screenshots/v2/admin-buses.png)

**Manage Schedules**

[![Manage Schedules](screenshots/v2/admin-schedules.png)](screenshots/v2/admin-schedules.png)

**Admin Booking**

[![Admin Booking](screenshots/v2/admin-booking.png)](screenshots/v2/admin-booking.png)

**Admin Bookings**

[![Admin Bookings](screenshots/v2/admin-bookings.png)](screenshots/v2/admin-bookings.png)



## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Yogesh-dev-2026/bus_booking_system.git
```

### 2. Navigate to the project directory

```bash
cd bus_booking_system
```

### 3. Create a virtual environment

```bash
python3 -m venv venv
```

### 4. Activate the virtual environment

**macOS / Linux:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Start the application

```bash
python app.py
```

Open the application in your browser:

http://127.0.0.1:5001

## Project Structure

```text
bus_booking_system/
│
├── app.py
├── db.py
├── schema.sql
├── requirements.txt
│
├── templates/
│   ├── admin/
│   └── other HTML templates
│
├── static/
│   └── style.css
│
├── screenshots/
│
└── README.md
```

## What I Learned

- Building web applications using Flask
- Handling routes and user sessions
- Implementing registration, login, and authentication
- Working with SQLite databases and SQL joins
- Validating user input through forms
- Managing bookings and seat availability
- Using Git and GitHub for version control

## Author

**Yogesh**

GitHub: [Yogesh-dev-2026](https://github.com/Yogesh-dev-2026)