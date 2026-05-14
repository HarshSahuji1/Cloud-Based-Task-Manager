# Cloud To-Do List

A full-stack To-Do List application using FastAPI and MongoDB Atlas. This project includes a Vanilla JavaScript frontend and a RESTful API backend.

**[Live Demo](https://todo-cloud-app-frontend.vercel.app/)**  
*(Note: Hosted on a free tier; the initial load may take 30-60 seconds as the server "wakes up.")*

## Features

- **CRUD Operations**: Create, read, update, and delete tasks.
- **Database Persistence**: Integrated with MongoDB Atlas for cloud storage.
- **Responsive UI**: CSS-based layout that works on mobile and desktop.
- **Asynchronous API**: Built with FastAPI and Motor for non-blocking I/O.
- **Data Validation**: Uses Pydantic V2 for schema enforcement.

## Tech Stack

- **Backend**: Python, FastAPI
- **Database**: MongoDB (Motor Driver)
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Environment**: Python-dotenv for configuration

## Prerequisites

- Python 3.8+
- MongoDB Atlas account (or local MongoDB instance)

## Installation and Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/cloud-todo.git
   cd cloud-todo
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**:
   Create a `.env` file in the root directory (refer to `.env.example`):
   ```env
   MONGODB_URL=your_mongodb_connection_string
   ```

5. **Run the application**:
   ```bash
   python main.py
   ```
   The application will be available at `http://localhost:8000`.

## API Documentation

Once the server is running, you can access the interactive API documentation (Swagger UI) at:
- `http://localhost:8000/docs`

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
