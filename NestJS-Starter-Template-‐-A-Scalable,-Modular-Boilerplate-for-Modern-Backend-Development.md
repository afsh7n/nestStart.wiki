#### **Introduction**
Welcome to the **NestJS Starter Template**, a robust boilerplate designed to simplify and accelerate backend development using the **NestJS framework**. This template incorporates best practices, modern tools, and a clean architecture, making it perfect for building scalable and maintainable applications. Whether you're a beginner or a seasoned developer, this project provides the foundation you need to focus on building features instead of infrastructure.

---

#### **Key Features**
1. **Modular Architecture**
   - Feature-based structure for encapsulated and maintainable code.
   - Easily add, update, or remove modules without affecting others.

2. **JWT Authentication**
   - Pre-configured authentication system.
   - Guarded routes for secure access.

3. **Database Integration**
   - Supports both **MySQL** and **PostgreSQL** with seamless switching.
   - Pre-configured database modules with **TypeORM**.

4. **Swagger Integration**
   - Auto-generated, interactive API documentation.
   - Bearer authentication support for secure API testing.

5. **Docker Support**
   - Containerized development environment.
   - Profiles for running with either MySQL or PostgreSQL.

6. **Environment-based Configuration**
   - Centralized management for development, staging, and production environments.
   - Uses the **ConfigModule** from NestJS for dynamic configuration.

7. **Reusable Components**
   - Shared decorators, pipes, filters, and utilities to speed up development.

8. **Nginx Integration**
   - Pre-configured as a reverse proxy for performance improvements and SSL support.

---

#### **Project Structure**
The following is a high-level overview of the project structure:

```plaintext
project-root/
├── docker/                  
│   ├── nginx/               # Nginx configuration and Dockerfile
│   ├── mysql/               # MySQL configuration and Dockerfile
│   ├── postgres/            # PostgreSQL configuration and Dockerfile
│   └── app/                 # Application-specific Dockerfile
├── src/                     
│   ├── modules/             # All feature modules
│   │   ├── user/            # User module (example)
│   │   └── auth/            # Authentication module
│   ├── common/              # Shared utilities and functionalities
│   ├── configs/             # Configuration files
│   ├── core/                # Core functionalities (e.g., database, logger)
│   └── main.ts              # Entry point of the application
├── .env                     # Environment variables
├── docker-compose.mysql.yml # Docker Compose for MySQL
├── docker-compose.postgres.yml # Docker Compose for PostgreSQL
```

---

#### **How to Use**

##### **Clone the Repository**
```bash
git clone https://github.com/afsh7n/nestStart.git
cd nestStart
```

##### **Set Up Environment Variables**
Create a `.env` file in the root directory with the following content:
```plaintext
PORT=3000
NODE_ENV=development
DB_TYPE=postgres
DB_HOST=postgres
DB_PORT=5432
DB_USERNAME=admin
DB_PASSWORD=password
DB_NAME=my_database
JWT_SECRET=my_super_secret_key
JWT_EXPIRES_IN=1h
```

##### **Run the Application**
- **Using Docker:**
  ```bash
  docker-compose -f docker-compose.postgres.yml up --build
  ```
- **Locally:**
  ```bash
  npm install
  npm run start:dev
  ```

---

#### **API Endpoints**

##### **Auth Module**
1. `POST /auth/register`
   - Register a new user.
   - Body: `{ "username": "user1", "email": "user1@example.com", "password": "password123" }`

2. `POST /auth/login`
   - Login and obtain a JWT token.
   - Body: `{ "username": "user1", "password": "password123" }`

##### **User Module**
1. `GET /users`
   - Retrieve a list of all users.
   - **Protected route**: Requires a valid JWT token.

---

#### **Technology Stack**
1. **Backend Framework**: NestJS
2. **Database**: MySQL/PostgreSQL (via Docker)
3. **ORM**: TypeORM
4. **Authentication**: JWT
5. **API Documentation**: Swagger
6. **Containerization**: Docker and Docker Compose
7. **Proxy**: Nginx

---

#### **How It Works**
1. **Authentication**:
   - The `AuthModule` handles user registration and login.
   - Routes are protected using `JwtAuthGuard`.

2. **Database Integration**:
   - The `DatabaseModule` dynamically connects to the database specified in `.env`.
   - Supports multiple environments with `ConfigModule`.

3. **API Documentation**:
   - Swagger is set up in `src/core/swagger/swagger.setup.ts`.
   - Automatically generates docs for all modules.

4. **Modular Design**:
   - Each feature is encapsulated in its module for better scalability and maintainability.

---

#### **Contributing**
We welcome contributions! Here’s how you can contribute:
1. Fork the repository.
2. Create a feature branch: `git checkout -b feature-name`.
3. Commit your changes: `git commit -m "Add new feature"`.
4. Push to the branch: `git push origin feature-name`.
5. Open a pull request.

---

#### **Future Plans**
1. Add unit and integration tests.
2. Extend support for GraphQL.
3. Set up CI/CD pipelines.
4. Improve caching with Redis integration.

---

#### **License**
This project is licensed under the **MIT License**. You are free to use, modify, and distribute it as you see fit.

---

Feel free to customize this Wiki based on your needs! 🚀