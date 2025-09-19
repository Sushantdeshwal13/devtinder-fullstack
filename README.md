# DevTinder (Fullstack Project)

This is my fullstack MERN project called **DevTinder**.  
I built it to practice how real-world apps like LinkedIn or Tinder for developers might work.  
The idea was simple: make a platform where users can sign up, log in, update their profile, see other users in the feed, and connect with them.

---

## What I Used
- **Frontend:** React (Vite), TailwindCSS, DaisyUI, React Router DOM, Redux Toolkit, Axios  
- **Backend:** Node.js, Express.js, MongoDB Atlas, JWT for authentication  
- **Extra:** CORS setup for frontend-backend connection, Redux DevTools for debugging  

---

## What I Built
 **Frontend**  
- Navbar, Footer, Login, Feed, Profile, Connections pages  
- Protected routes (if not logged in → redirect to login)  
- Login & Logout flow that updates the Navbar instantly  
- Profile edit feature with toast notifications  
- Connection requests system (Accept/Reject)  
- Signup new users  
- Clean UI with Tailwind + DaisyUI  

 **Backend**  
- Auth system with JWT (login/signup)  
- Middleware for protecting APIs  
- APIs for user profile, feed, and connections  
- Connection request flow (send, accept, reject)  
- Logout API  

---

## Folder Structure
Devtinderfullstack/
│── backend/ -> Node.js + Express + MongoDB
│── frontend/ -> React + Vite + Tailwind + Redux
