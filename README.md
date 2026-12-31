# Rent-Ease-Furniture-Appliance-Rental-Platform-project


RentEase is a responsive, web-based monthly rental platform for essential furniture and home appliances. Built for students and working professionals who relocate frequently, RentEase eliminates high upfront purchasing costs, simplifies relocation, and includes built-in maintenance support.

🎯 Problem Statement & Objectives

Urban renters often face high upfront costs when furnishing a new home, logistical challenges during relocation, and poor maintenance support. RentEase addresses these challenges by providing:

Affordable Monthly Rentals: Transparent monthly pricing with refundable security deposits.

Flexible Tenure Plans: 3-month (standard), 6-month (10% off), and 12-month (20% off) rental plans.

Hassle-Free Management: Easy delivery scheduling, tenure extensions, return pickups, and maintenance requests.

Sustainable Living: Promotes circular consumption and reduces unnecessary one-time purchases.

✨ Key Features

🛍️ Customer Experience

Interactive Product Catalog: Browse Furniture (beds, sofas, study & dining tables) and Appliances (fridges, washing machines, smart TVs, microwaves) with live search, category filtering, and price sorting.

Dynamic Tenure Pricing: Select 3, 6, or 12-month plans in the product modal to see real-time discounted monthly rent and refundable deposit details.

Slide-Out Cart & Checkout: View itemized monthly rent, security deposit, and total upfront payable amount. Schedule a delivery date, city, and address with automatic inventory stock updates.

My Rentals Dashboard: Track active subscriptions, extend tenures by +3 months, schedule return pickups, submit maintenance tickets, and view past rental history.

Multi-City Support: Switch between active service areas (Bengaluru, Mumbai, Delhi NCR, Hyderabad, Pune).

🛠️ Admin & Vendor Dashboard

Live KPI Overview: Real-time tracking of Active Rentals, Monthly Recurring Revenue (MRR in ₹), Product Utilization Rate, and Open Maintenance Tickets.

Inventory Management (CRUD): Add new products, edit pricing/stock/details, or remove items from the catalog.

Order & Delivery Management: Update order statuses (Scheduled → Delivered → Active → Pickup Scheduled → Returned).

Maintenance & Claims: Track and resolve customer maintenance tickets (Open → In Progress → Resolved).

Service Area Controls: Activate or pause operations in specific cities with one click.

🔄 Quick Demo Role Switcher

Toggle instantly between Customer and Admin / Vendor views directly from the top navigation bar or the Sign In modal.

🧰 Tech Stack

Frontend: HTML5, CSS3, Vanilla JavaScript (ES6 Modules)

Styling & Icons: Tailwind CSS (CDN), Google Fonts (Inter), FontAwesome 6

Backend / Storage: Firebase Auth & Cloud Firestore integration with an automatic Local Demo Mode fallback when offline or unconfigured.

🚀 Getting Started

Run Locally

Clone or download this repository:

git clone https://github.com/yourusername/rentease.git


Open index.html (or rentease.html) directly in any modern web browser—no build step or local server required.

Deploy on GitHub Pages

Ensure the main file is named index.html in the root of your repository.

Go to your repository Settings → Pages.

Under Build and deployment, select the main branch and / (root) folder, then click Save.

Your live site will be available at https://yourusername.github.io/rentease/.

🗺️ Future Enhancements

Online payment gateway integration & auto-renewals

Subscription room bundles (e.g., 1BHK / Studio Packs)

Native mobile applications (iOS & Android)

Smart appliance usage tracking & furniture customization options

📄 License

This project is open-source and available under the MIT License.
