

# ServiLink

**ServiLink** is a MERN-based service marketplace platform inspired by Urban Company. It connects customers with service providers for a wide range of on-demand services such as home cleaning, appliance repair, beauty, fitness, and more.

## 🚀 Features

* **User Authentication & Authorization**

  * Secure login/signup with JWT authentication
  * Separate dashboards for customers and service providers

* **Service Listings & Categories**

  * Browse services by category (e.g., Home, Beauty, Fitness)
  * Search and filter services with ease

* **Booking & Scheduling**

  * Customers can book services for a specific date and time
  * Real-time availability checking for service providers

* **Provider Management**

  * Service providers can register, add/edit their services, and manage bookings
  * Ratings & reviews from customers

* **Payment Integration** *(future scope)*

  * Secure payment gateway for hassle-free transactions

* **Admin Panel**

  * Manage users, providers, and services
  * View booking analytics and reports

## 🛠️ Tech Stack

* **Frontend**: React.js, Redux, Tailwind CSS
* **Backend**: Node.js, Express.js
* **Database**: MongoDB, Mongoose
* **Authentication**: JWT, bcrypt
* **Other Tools**: Axios, Multer (for image uploads), Cloudinary (for media storage)

## 📂 Project Structure

```
ServiLink/
│── client/             # React frontend  
│── server/             # Express backend  
│── models/             # MongoDB schemas  
│── routes/             # API routes  
│── controllers/        # Business logic  
│── config/             # DB & JWT configs  
│── package.json  
│── README.md  
```

## ⚡ Getting Started

1. Clone the repository

   ```bash
   git clone https://github.com/your-username/ServiLink.git
   cd ServiLink
   ```
2. Install dependencies for both frontend and backend

   ```bash
   cd client && npm install  
   cd ../server && npm install  
   ```
3. Add environment variables (`.env`) for MongoDB URI, JWT secret, and Cloudinary keys.
4. Run the development servers

   ```bash
   cd server && npm run dev  
   cd client && npm start  
   ```
5. Open **[http://localhost:3000](http://localhost:3000)** to explore ServiLink.

## 🌟 Future Enhancements

* Integrated payment gateway (Razorpay/Stripe)
* Push notifications for bookings
* AI-based recommendation of service providers
* Mobile app version (React Native)

---
