# 💬 React Native 1:1 Chat App
A simple **real-time 1:1 chat app** built with **React Native (frontend)** and **Node.js + Express + Socket.IO (backend)**. Data is stored in **MongoDB/Postgres** with JWT authentication.

## Demo Link

🔗https://talk-a-tive-7fgq.onrender.com/
 
## 🚀 Features 

- Register & Login (JWT Auth)

- User list to start chat

- Real-time messaging (Socket.IO)

- Messages saved in DB

- Typing indicator

- Online/Offline status

- Delivery & Read receipts
  
## 🛠️ Tech Stack

- **Frontend:** React Native, Socket.IO Client, Axios
- **Backend:** Node.js, Express, Socket.IO, JWT, bcrypt
- **Database:** MongoDB or Postgres

## 🔐 API Endpoints
```bash
- POST /auth/register
- POST /auth/login
- GET /users
- GET /conversations/:id/messages
```

## 🔌 Socket Events

- **message:send** → send new message

- **message:new** → receive new message

- **typing:start** | typing:stop

- **message:**read

## ▶️ Run Locally

### Clone the project
```bash
  git clone https://github.com/piyush-eon/mern-chat-app
```

### Go to the project directory
```bash
  cd Chat-App
```

### Install dependencies
```bash
  npm install
```

```bash
  cd frontend/
  npm install
```

### Start the server
```bash
  npm run start
```
### Start the Client
```bash
  //open now terminal
  cd frontend
  npm start
```

### Mobile
```bash
cd mobile
npm install
npx expo start
```

## 📌 Roadmap

- Push notifications

- Media/file sharing

- Group chats

## 📝 License

MIT
  
 
