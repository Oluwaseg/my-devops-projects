# MEAN Stack Book Register — AWS EC2 Deployment

A simple Book Register application deployed on an AWS EC2 instance running Ubuntu Server 24.04.

This project was part of a DevOps learning exercise focused on deploying a web application to a Linux server and getting its different components to work together.

The application allows users to add books, view registered books, and delete existing records. Nothing particularly complicated on the frontend, but the interesting part was setting up the server, installing the required software, connecting the database, and making the application accessible over the internet.

## Original Course Material and Technical Adjustments

This project was based on a course assignment titled **MEAN Stack Deployment to Ubuntu in AWS**.

The original material provided the general deployment process and application requirements, but some of its instructions were written around older software versions and configurations. Rather than follow those instructions exactly, I updated parts of the setup to work with the current environment while keeping the original MEAN stack architecture and application requirements.

Some of the adjustments included:

| Original course instructions | Implementation used |
|---|---|
| Ubuntu Server 20.04 | Ubuntu Server 24.04 LTS |
| EC2 t2.nano | EC2 t3.micro |
| Node.js 12 | Node.js 26 LTS |
| MongoDB 3.4 | MongoDB 8.0 |
| Older MongoDB repository configuration | Official MongoDB 8.0 repository for Ubuntu 24.04 |
| Older Express and Mongoose patterns | Modern Express 5 and Mongoose 9 APIs |

I also updated parts of the application code where older methods and patterns were no longer appropriate.

One example is the use of modern asynchronous Mongoose operations instead of older callback-based database operations. I also used Express middleware to parse JSON requests and serve the frontend.

**AngularJS 1.6.4 was intentionally retained** because it was part of the original assignment's frontend requirements. The goal wasn't to redesign the project around a different frontend framework, but to modernize the deployment environment while preserving the original exercise.

The original course material served as the starting point; the final implementation reflects the adjustments needed to get the application running successfully on the EC2 instance.

## What I built

The application follows the MEAN stack architecture:

- **MongoDB** — Stores the book records.
- **Express.js** — Handles the application's API routes.
- **AngularJS 1.6.4** — Powers the frontend and communicates with the backend.
- **Node.js** — Runs the Express application.

I also used **Nginx** as a reverse proxy so that incoming HTTP requests could reach the Express application without exposing its application port directly.

## Tech stack and infrastructure

| Component | Technology |
|---|---|
| Cloud provider | AWS |
| Compute | Amazon EC2 |
| Operating system | Ubuntu Server 24.04 LTS |
| Instance type | t3.micro |
| Database | MongoDB 8.0 |
| Runtime | Node.js 26 LTS |
| Backend | Express.js 5 |
| ODM | Mongoose 9 |
| Frontend | AngularJS 1.6.4 |
| Web server | Nginx |
| Package manager | npm |

## Architecture

The application uses a straightforward request flow:

```text
                  User's Browser
                        |
                        | HTTP (Port 80)
                        v
                      Nginx
                        |
                        | Reverse Proxy
                        v
                Express Application
                    (Port 3300)
                        |
                        | Mongoose
                        v
                     MongoDB
                (Local Port 27017)
```

Nginx handles incoming HTTP requests and forwards them to Express, which processes API requests and communicates with MongoDB.

MongoDB runs locally on the EC2 instance, so there was no need to expose its database port publicly.

## Project structure

```text
Books/
│
├── apps/
│   ├── models/
│   │   └── book.js
│   │
│   └── routes.js
│
├── public/
│   ├── index.html
│   └── script.js
│
├── server.js
├── package.json
└── package-lock.json
```

A quick look at what each part does:

- `server.js` initializes Express, configures middleware, connects to MongoDB, and starts the server.
- `apps/models/book.js` defines the Mongoose schema for book records.
- `apps/routes.js` contains the API endpoints for creating, retrieving, and deleting books.
- `public/index.html` contains the application interface.
- `public/script.js` handles frontend interactions using AngularJS and `$http`.

## Deployment process

### 1. Creating the EC2 instance

I launched an EC2 instance using Ubuntu Server 24.04 LTS in the AWS Europe (Stockholm) region.

The instance was configured with a t3.micro instance type and an 8 GB gp3 EBS root volume.

![AWS EC2 instance summary](images/aws-summary.png)

### 2. Setting up the server

After launching the instance, I connected through SSH using my private key.

I created a separate Linux user for the project instead of doing all the work with the default Ubuntu account. I also granted the new user sudo privileges and verified that the account could execute administrative commands.

![Linux user setup](images/user-setup.png)

I then updated the system packages:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

![Ubuntu system update](images/updating-ubuntu.png)

### 3. Installing Node.js

I used NVM (Node Version Manager) to install and manage Node.js.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

source ~/.bashrc

nvm install --lts
nvm alias default 'lts/*'
```

I verified the installation using:

```bash
node -v
npm -v
```

![NVM and Node.js setup](images/nvm-setup.png)

### 4. Installing MongoDB

I installed MongoDB 8.0 using its official Ubuntu 24.04 (Noble) package repository.

After installation, I enabled the MongoDB service so it would start automatically when the instance boots.

```bash
sudo systemctl enable mongod
sudo systemctl start mongod
```

To verify that MongoDB was running:

```bash
sudo systemctl status mongod
```

I also tested the database connection with:

```bash
mongosh --eval 'db.runCommand({ ping: 1 })'
```

The database returned a successful response.

![MongoDB installation](images/install-mongodb.png)

![MongoDB running](images/mongodb-running.png)

### 5. Creating the application

With the server and database ready, I created the project directory and initialized a Node.js application.

```bash
mkdir ~/Books
cd ~/Books

npm init -y
npm install express mongoose
```

I created the application structure, including the model, routes, frontend files, and main server entry point.

The book schema contains four main fields:

| Field | Type | Validation |
|---|---|---|
| name | String | Required |
| isbn | String | Required and unique |
| author | String | Required |
| pages | Number | Required, minimum of 1 |

I also enabled timestamps so MongoDB records when each book was created or updated.

![Book model configuration](images/setting-book-model.png)

### 6. Implementing the backend

I used Express to implement three API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/book` | Retrieve all books |
| POST | `/book` | Add a new book |
| DELETE | `/book/:isbn` | Delete a book using its ISBN |

The application uses Mongoose to interact with MongoDB.

I also included basic error handling for failed requests, missing records, and duplicate ISBN values.

![Express routes configuration](images/configure-express-routes.png)

### 7. Building the frontend

The frontend uses AngularJS 1.6.4, following the original assignment's requirements.

It provides a form for entering a book's name, ISBN, author, and page count. Registered books are displayed in a table, with an option to delete individual records.

AngularJS `$http` handles communication with the Express API.

![Frontend implementation](images/testing-frontend-local.png)

### 8. Testing the backend

Before making the application publicly accessible, I tested the API directly from the EC2 instance using `curl`.

**Retrieving books:**

```bash
curl -i http://localhost:3300/book
```

**Adding a book:**

```bash
curl -i -X POST http://localhost:3300/book \
-H "Content-Type: application/json" \
-d '{
  "name": "The DevOps Handbook",
  "isbn": "978-0321919168",
  "author": "Gene Kim",
  "pages": 480
}'
```

The request returned `201 Created`, along with the saved book document.

![Creating and retrieving a book](images/create-and-get-book.png)

**Deleting a book:**

```bash
curl -i -X DELETE http://localhost:3300/book/978-0321919168
```

The API returned a successful deletion response. I performed another GET request afterwards to confirm that the record was no longer present.

![Deleting a book](images/delete-book.png)

### 9. Installing and configuring Nginx

Once the application was working locally, I installed Nginx:

```bash
sudo apt install nginx -y
```

I created a dedicated Nginx site configuration at:

```text
/etc/nginx/sites-available/books
```

The configuration forwards incoming HTTP requests to the Express application running on port 3300.

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3300;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

I enabled the configuration, disabled the default Nginx site to avoid a server-name conflict, and tested the configuration.

```bash
sudo ln -s /etc/nginx/sites-available/books /etc/nginx/sites-enabled/

sudo rm /etc/nginx/sites-enabled/default

sudo nginx -t
sudo systemctl reload nginx
```

![Nginx installation](images/install-nginx.png)

### 10. Accessing the deployed application

With Nginx configured and running, I accessed the application through the EC2 instance's public IPv4 address.

The application loaded successfully in the browser.

![Deployed Book Register application](images/deployed.png)
![Deployed Book Register application 2](images/deployed1.png)

![Frontend testing](images/testing-frontend.png)

## What I verified

I tested the main application functionality rather than stopping at a successful server startup.

- [x] Connected to the EC2 instance through SSH.
- [x] Created a separate Linux user with sudo access.
- [x] Updated Ubuntu and installed the required packages.
- [x] Installed and verified Node.js.
- [x] Installed and started MongoDB.
- [x] Connected Express to MongoDB through Mongoose.
- [x] Created the book model and API routes.
- [x] Successfully added a book through the API.
- [x] Retrieved the saved book from MongoDB.
- [x] Deleted the book and confirmed it was removed.
- [x] Served the AngularJS frontend through Express.
- [x] Configured Nginx as a reverse proxy.
- [x] Accessed the application through the EC2 public IP.

## A few things I learned

This exercise gave me practical experience working with a cloud-hosted Linux server rather than just running an application on my local machine.

A few things stood out:

- Setting up a server involves more than installing the application dependencies. Users, permissions, system updates, and services all matter.
- MongoDB and Express need to communicate correctly before the frontend can do anything useful.
- Testing API endpoints with `curl` made it easier to isolate backend issues before involving the browser.
- Nginx made it possible to expose the application through the standard HTTP port while keeping Express on its own internal application port.
- Small configuration issues, like having two enabled Nginx sites competing for port 80, are part of the practical troubleshooting involved in deployment.

## Running the application

To run the application again, start the EC2 instance and connect through SSH.

Navigate to the project directory:

```bash
cd ~/Books
```

Start the application:

```bash
node server.js
```

Once the server is running and Nginx is active, access the application through the instance's current public IPv4 address.

**Note:** The application is started manually with Node.js. It is not configured with a process manager, so the Node.js process must remain running for the application to be available.

---

This was a useful exercise in bringing together Linux administration, cloud infrastructure, database setup, backend development, and web server configuration in one deployment.