# Online Bookstore Web App

## Project Overview
The Online Bookstore Web App is a simple e-commerce application where users can browse books, search by categories, add books to a shopping cart, and place orders online.

This project was created to explore scalability challenges and engineering trade-offs in software system design.

---

## Features
- User Authentication
- Browse Books
- Search by Category
- Shopping Cart
- Order Placement
- Order History

---

## Tech Stack
### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

---

## Scalability Challenges
- Slow database queries with large datasets
- Increased server load during high traffic
- Difficult maintenance in monolithic architecture

---

## Improvements & Solutions
### Database Optimization
- Added indexing
- Query optimization
- Pagination

### Caching Strategy
- Redis caching for popular books
- Reduced database load

### Modularity
- Authentication module
- Cart module
- Payment module

### Load Balancing
- Multiple server instances
- Improved traffic distribution

---

## Engineering Trade-Offs
| Approach | Benefits | Drawbacks |
|----------|----------|-----------|
| Monolithic | Easier to build | Harder to scale |
| Modular | Better maintainability | More complex |
| Caching | Faster performance | Cache invalidation issues |

---

## Future Scaling Plan
- Cloud deployment
- Auto-scaling servers
- Distributed databases
- Microservices architecture

---

## Conclusion
This project demonstrates how engineering decisions affect scalability, maintainability, performance, and system reliability in real-world applications.
