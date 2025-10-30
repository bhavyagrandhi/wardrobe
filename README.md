# wardrobe-manager-full

A full MEAN-style project (backend + Angular frontend) with real-time updates using Socket.io.
This package demonstrates all CRUD operations and real-time propagation of changes to connected clients.

## Quick start (without Docker, using MongoDB Atlas)
1. Backend:
   - cd server
   - copy .env.example to .env and set MONGO_URI (your Atlas connection string)
   - npm install
   - npm start
2. Frontend:
   - cd frontend
   - npm install
   - npm start
   - open http://localhost:4200

## Quick start (with Docker - local Mongo)
1. Create a `.env` in project root with:
   MONGO_URI=mongodb://mongo_local:27017/wardrobeDB
2. docker-compose up --build
3. Frontend: http://localhost:4200
   API: http://localhost:4000/api/items

## Notes
- Do NOT commit your Atlas credentials.
- The backend emits `itemsChanged` via Socket.io whenever items are created/updated/deleted.
- The frontend listens to `itemsChanged` and updates the UI immediately.
