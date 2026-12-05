# RideNest
Vehicle rental website with vehicle filtering, booking form, price calculation. HTML, CSS, JavaScript.
# 🚗 RideNest – Vehicle Rental Website

RideNest is a simple, responsive vehicle rental website where users can browse cars, bikes and scooters, pick rental dates and confirm a demo booking. It is built with plain **HTML, CSS and JavaScript**, with no frameworks or backend.

> **Note:** This is a student project demo. It does not save or process real bookings or payments.

## ✨ Features

- **Responsive design** that works on desktop, tablet and mobile
- **Sticky navigation bar** with smooth scrolling to each section
- **Vehicle search and filter** by type (All, Cars, Bikes, Scooters)
- **Six sample vehicles** with icons, descriptions and daily prices in ₹
- **One-click "Book now"** that pre-selects the vehicle in the booking form
- **Automatic price calculation** based on pickup and return dates (rental days and total amount)
- **Form validation** for name, 10-digit phone number and dates (return date cannot be before pickup date)
- **Booking confirmation summary** with a randomly generated demo booking ID
- **"Why Choose Us"** section and contact footer
- **Accessibility touches**: semantic HTML, labelled form fields, ARIA live region for confirmation, visually hidden labels

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and semantic markup |
| CSS3 | Styling, Grid/Flexbox layout, responsive media queries |
| JavaScript (ES6) | Filtering, price calculation, form handling |

## 📁 Project Structure

```
ridenest/
├── index.html    # Page markup
├── style.css     # Styles and responsive layout
├── script.js     # Search filter, booking logic and confirmation
└── README.md
```

## 🚀 Getting Started

No installation or build step is needed.

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ridenest.git
   ```
2. **Open the project folder**
   ```bash
   cd ridenest
   ```
3. **Open `index.html`** in your browser (double-click it, or use an extension like VS Code's Live Server).

## 💡 How It Works

1. Choose a vehicle type and click **Search vehicles** to filter the list.
2. Click **Book now** on a vehicle. The booking form opens with that vehicle selected.
3. Enter your name, phone number, pickup date and return date.
4. The **rental days** and **total amount** update automatically.
5. Click **Confirm demo booking** to see your booking summary.
6. Click **Book another vehicle** to start over.

## 🚘 Available Vehicles

| Vehicle | Type | Price / day |
|---------|------|-------------|
| Toyota Camry | Car | ₹2,500 |
| Hyundai Creta | Car | ₹2,000 |
| Mahindra Thar | Car | ₹3,000 |
| Royal Enfield | Bike | ₹1,200 |
| Yamaha R15 | Bike | ₹1,000 |
| Honda Activa | Scooter | ₹700 |

## 🔮 Future Improvements

- Add a backend and database to store real bookings
- User login and booking history
- Vehicle availability check by date
- Online payment integration
- Image gallery for each vehicle
- Prevent selecting past dates

## 📸 Screenshots

_Add screenshots of your project here._

```md
![Home page](screenshots/home.png)
![Booking form](screenshots/booking.png)
```

## 👤 Author

**[Your Name]**
GitHub: [@your-username](https://github.com/your-username)

## 📄 License

This project is created for educational purposes. You are free to use and modify it for learning.
