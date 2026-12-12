#  Campusly – Your Campus, Connected

**Campusly** is a full-stack campus engagement platform designed to bring students, academic resources, and campus activities together in one place. It provides a centralized space where students can share learning materials, discover events, and connect with their college community.

## Features

### 📚 Academic Resource Sharing
- Upload and share notes, assignments, books, and previous-year question papers.
- Browse and download resources shared by other students.
- Like and bookmark useful resources.
- Access contributor information.

###  Campus Events
- Explore upcoming campus events.
- View event details.
- Register for events.

### 🔍 Lost & Found
- Create posts for lost and found belongings.
- Browse listings shared by other students.
- Help reconnect lost items with their owners.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Python, Django, Django REST Framework |
| Database | PostgreSQL (Supabase) |
| Authentication | JSON Web Tokens (JWT) |
| API Communication | Axios |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## Project Architecture

Campusly follows a client-server architecture:

- **Frontend:** React.js provides the user interface and communicates with backend APIs.
- **Backend:** Django REST Framework handles business logic, authentication, and API requests.
- **Database:** Supabase PostgreSQL stores application data.
- **File Storage:** Supabase Storage manages uploaded academic resources and media.

## 📁 Project Structure

```text
Campusly/
│
├── backend/
│   ├── accounts/
│   ├── resources/
│   ├── events/
│   ├── lostfound/
│   ├── config/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── Components/
│   │   ├── ...
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Python
- Node.js and npm
- Git
- Supabase account

### 1. Clone the Repository

```bash
git clone https://github.com/tejalmhatre29/Campusly.git

cd Campusly
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the backend directory and configure:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=your_database_host
DB_PORT=5432

CORS_ALLOWED_ORIGINS=http://localhost:3000

SUPABASE_S3_ENDPOINT=your_supabase_s3_endpoint
SUPABASE_STORAGE_DOMAIN=your_supabase_storage_domain
SUPABASE_S3_ACCESS_KEY=your_supabase_access_key
SUPABASE_S3_SECRET_KEY=your_supabase_secret_key
SUPABASE_S3_REGION=your_supabase_region
```

Run database migrations:

```bash
python manage.py migrate
```

Start the Django development server:

```bash
python manage.py runserver
```

Backend will run at:

`http://127.0.0.1:8000/`

### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure the backend API base URL in the frontend to point to:

```text
http://127.0.0.1:8000/api/
```

Start the React development server:

```bash
npm start
```

Frontend will run at:

`http://localhost:3000/`

## 🚀 Deployment

Campusly uses:

- **Vercel** for frontend hosting.
- **Render** for backend hosting.
- **Supabase** for PostgreSQL database and file storage.

## 🔐 Security

- JWT-based authentication.
- Environment variables for sensitive configuration.
- CORS configuration for frontend-backend communication.
- Protected backend API endpoints.
