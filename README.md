<<<<<<< HEAD
# EduTrack – Student Management System

**EduTrack** is a modern full‑stack student management application built with:

- **Backend** – Flask (Python) with JWT authentication, SQLAlchemy ORM, and MySQL support. All CRUD operations for users, students, courses, and enrollments are already implemented as blueprints.
- **Frontend** – Vite + React 19 using functional components and React‑Router‑Dom for navigation. The UI is designed to be clean, responsive, and easy to extend.

## What’s Already Done
- API endpoints for authentication, student, course, and enrollment resources.
- CORS configured for the React front‑end.
- Basic UI scaffold with `App.jsx`, routing, and a few placeholder pages.

## What Needs Finishing (Neat UI & Backend)
| Area | Tasks |
|------|-------|
| **Backend** | • Add a **database migration script** (e.g., Flask‑Migrate) to create tables automatically.
| | • Implement missing **enrollment routes** (`enrollments.py`).
| | • Write unit tests for each blueprint using `pytest` and `pytest‑flask`.
| | • Add Swagger/OpenAPI documentation (e.g., `flasgger`).
| **Frontend** | • Create reusable UI components: `Navbar`, `Sidebar`, `ProtectedRoute`.
| | • Build pages: `Login`, `Register`, `StudentList`, `StudentForm`, `CourseList`, `CourseForm`, `EnrollmentList`.
| | • Integrate the API with **axios** service layer (folder `services/api.js`).
| | • Add form validation (use `react‑hook‑form` or simple checks).
| | • Apply a modern UI kit (e.g., **Tailwind CSS** or **MUI**) for a neat look.
| | • Implement global state (Context API) for auth token handling.
| **Dev Ops** | • Provide a `.env.example` with required variables (`FLASK_APP`, `DATABASE_URL`, `JWT_SECRET_KEY`).
| | • Dockerise the app with separate containers for Flask and React.
| | • Add CI workflow (GitHub Actions) to run linting and tests.

## Suggested Project Structure (after finishing)
```
my-app/
├─ backend/
│  ├─ app.py
│  ├─ config.py
│  ├─ database.py
│  ├─ model.py
│  ├─ routes/
│  │   ├─ auth.py
│  │   ├─ students.py
│  │   ├─ courses.py
│  │   └─ enrollments.py
│  ├─ migrations/               # Flask‑Migrate files
│  └─ tests/                    # pytest suite
├─ frontend/
│  ├─ src/
│  │   ├─ assets/
│  │   ├─ components/          # Navbar, Card, FormInput, etc.
│  │   ├─ context/             # AuthContext, UIContext
│  │   ├─ pages/               # Login.jsx, Students.jsx, …
│  │   ├─ services/            # api.js
│  │   └─ App.jsx
│  ├─ public/
│  └─ package.json
├─ docker-compose.yml
├─ .env.example
└─ README.md   ← (this file)
```

## Next Steps for You
1. **Create the missing backend route** `backend/routes/enrollments.py` following the pattern of `students.py` and `courses.py`.
2. **Add the UI components** in `frontend/src/components` and the corresponding pages in `frontend/src/pages`.
3. **Set up Tailwind** (or another UI library) to give the app a polished look.
4. **Write tests** for each endpoint and UI component.
5. **Dockerise** the application using the provided `docker-compose.yml` template (you can generate it or let me know if you need help with it).

Once these steps are completed, your project will be a production‑ready student management system ready for deployment.

Feel free to ask for any specific file implementations, styling details, or deployment scripts!
=======
# StudentHub – Free Online Learning Platform
## Complete AWS Deployment Guide (React + Flask + Gunicorn + Nginx + RDS + ALB)

A full-stack online learning platform developed using React, Flask, and MySQL, deployed on Amazon Web Services (AWS).

This project demonstrates how to deploy a full-stack application from a local Windows machine to AWS EC2, connect it to Amazon RDS, configure Nginx and Gunicorn, and expose the application through an AWS Application Load Balancer.

---

# 1. Project Overview

StudentHub is a free online learning platform with separate student and administrator authentication.

### Application Technologies

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Frontend Build Tool | Vite |
| Backend | Python Flask |
| Application Server | Gunicorn |
| Web Server | Nginx |
| Database | Amazon RDS MySQL |
| Compute | Amazon EC2 |
| Load Balancer | AWS Application Load Balancer |
| Database ORM | Flask-SQLAlchemy |
| Authentication | JWT |
| Operating System | Amazon Linux 2023 |

### Application Features

- Student registration and login
- Administrator login
- Student management
- Course management
- Course enrollment
- REST API integration
- JWT authentication
- MySQL database connectivity
- React-based user interface

---

# 2. Deployment Architecture

Initially, the application files are available on a local Windows machine.

We will transfer both frontend and backend files to one EC2 instance.

The EC2 instance will run:
- Nginx – serves React frontend files.
- Gunicorn – runs the Flask backend.
- Flask – handles application logic and API requests.

Amazon RDS will host the MySQL database separately.

An Application Load Balancer will be configured in front of EC2.

### Final AWS Architecture

```text
                    USERS
                      |
                      |
                      v
          Application Load Balancer
                 (Port 80/443)
                      |
                      |
                Target Group
                  (Port 80)
                      |
                      v
              AMAZON EC2 INSTANCE
             (Amazon Linux 2023)
                      |
             +--------+--------+
             |                 |
             v                 v
          NGINX             GUNICORN
         Port 80           Port 5000
             |                 |
             v                 v
       REACT FRONTEND      FLASK BACKEND
       /var/www/...       /home/ec2-user/
             |                 |
             |                 |
             +--------+--------+
                      |
                      v
                  AMAZON RDS
                  MYSQL DB
                  Port 3306
```

### Important

Both Nginx and Gunicorn run on the same EC2 instance.

Nginx serves React files and forwards API requests to Gunicorn through localhost.

Gunicorn does not need to be publicly accessible.

---

# 3. Local Machine Project Structure

Initially, your application is available on your Windows machine.

Example project structure:

```text
StudentHub/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
└── backend/
    ├── app.py
    ├── config.py
    ├── database.py
    ├── models.py
    ├── routes/
    ├── requirements.txt
    └── .env
```

Your actual filenames may differ. Use the filenames and application entry point present in your project.

Example local directory:

```text
C:\Users\YOUR_USERNAME\OneDrive\Desktop\My-app
```

Open PowerShell and navigate to the project:

```powershell
cd C:\Users\YOUR_USERNAME\OneDrive\Desktop\My-app
```

---

# 4. Prepare the React Frontend on Your Local Machine

Before copying the frontend to EC2, create a production build.

### Step 1: Navigate to Frontend

```powershell
cd frontend
```

### Step 2: Install Dependencies

```powershell
npm install
```

### Step 3: Configure API Base URL

Your frontend should communicate with Flask through the Nginx reverse proxy.

For example, if you use Axios:

```javascript
import axios from "axios";

const api = axios.create({
    baseURL: "/api"
});

export default api;
```

This allows React to send API requests using the same domain as the frontend.

Example:

```text
/api/auth/login
/api/students
/api/courses
/api/enrollments
```

Nginx will forward these requests to Flask.

Avoid hardcoding the EC2 private IP or localhost address in the production frontend.

### Step 4: Build the React Application

```powershell
npm run build
```

Vite generates a production directory:

```text
frontend/
    dist/
        index.html
        assets/
```

These files will be served by Nginx.

### Step 5: Verify Production Build

```powershell
dir dist
```

Make sure `index.html` and the assets directory exist.

---

# 5. Prepare the Flask Backend on Your Local Machine

Navigate to the backend directory:

```powershell
cd ..\backend
```

Check your application files:

```powershell
dir
```

Verify that you have:
- app.py
- config.py
- database.py
- routes/
- requirements.txt

### Step 1: Verify requirements.txt

Make sure the required Python dependencies are included.

Example:

```text
Flask
Flask-Cors
Flask-SQLAlchemy
Flask-JWT-Extended
PyMySQL
python-dotenv
gunicorn
```

Use the actual dependencies required by your project.

If necessary, generate the requirements file from your local virtual environment:

```powershell
pip freeze > requirements.txt
```

Review the generated file before deployment.

### Step 2: Check Database Configuration

Your Flask application should read its database settings from environment variables.

Example configuration:

```python
import os

DB_USER = os.getenv("DB_USER")
DB_PASSWORD = os.getenv("DB_PASSWORD")
DB_HOST = os.getenv("DB_HOST")
DB_PORT = os.getenv("DB_PORT", "3306")
DB_NAME = os.getenv("DB_NAME")

SQLALCHEMY_DATABASE_URI = (
    f"mysql+pymysql://{DB_USER}:{DB_PASSWORD}"
    f"@{DB_HOST}:{DB_PORT}/{DB_NAME}"
)
```

Adapt this to your existing configuration.

### Step 3: Protect Sensitive Files

Never upload your local virtual environment.

Do not upload:
- venv/
- __pycache__/
- .git/
- Local database files if they are not needed.
- Development-only files.

Do not commit passwords, private keys or database credentials to GitHub.

We will create the production `.env` file directly on EC2.

---

# 6. Create an EC2 Instance

Open AWS Management Console.

Navigate to:

```text
AWS Console → EC2 → Instances → Launch Instances
```

### Instance Configuration

| Setting | Value |
|---|---|
| Name | StudentHub-Application |
| AMI | Amazon Linux 2023 |
| Instance Type | t3.small or suitable size |
| Key Pair | Create/select SSH key |
| Storage | Suitable EBS volume |
| Network | Your selected VPC |
| Public IP | Enable if using direct SSH access |

The instance will host both the frontend and backend.

### Security Group Configuration

Create a security group:

```text
StudentHub-EC2-SG
```

For the initial deployment, before ALB creation:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Your public IP |
| HTTP | 80 | Your public IP (temporary testing) |

After configuring the ALB, change the HTTP inbound rule to allow traffic from the ALB security group instead.

Do not expose Gunicorn port 5000 publicly.

Launch the instance.

---

# 7. Connect to EC2 from Windows

Open PowerShell.

Navigate to the location of your downloaded private key.

Example:

```powershell
cd C:\Users\YOUR_USERNAME\Downloads
```

Connect:

```powershell
ssh -i studenthub-key.pem ec2-user@<EC2_PUBLIC_IP>
```

Replace the placeholder with your EC2 public IPv4 address.

If the connection is successful, you will enter the EC2 terminal.

Example:

```text
[ec2-user@ip-10-0-1-25 ~]$
```

---

# 8. Install Required Packages on EC2

Update Amazon Linux:

```bash
sudo dnf update -y
```

Install Python:

```bash
sudo dnf install python3 python3-pip -y
```

Install Nginx:

```bash
sudo dnf install nginx -y
```

Install Git:

```bash
sudo dnf install git -y
```

Check versions:

```bash
python3 --version
pip3 --version
nginx -v
```

**Note:** Node.js is not required on EC2 when you build React on your Windows machine and upload the production `dist` directory.

---

# 9. Copy React Frontend Files from Local Machine to EC2

We will use SCP to transfer the production build.

SCP securely copies files from your Windows machine to EC2 using SSH.

Open a new PowerShell window on your local machine.

Navigate to the project:

```powershell
cd C:\Users\YOUR_USERNAME\OneDrive\Desktop\My-app
```

Copy the React production build:

```powershell
scp -i C:\Users\YOUR_USERNAME\Downloads\studenthub-key.pem -r .\frontend\dist ec2-user@<EC2_PUBLIC_IP>:/home/ec2-user/
```

After successful transfer, connect to EC2.

Check the files:

```bash
ls -la /home/ec2-user/dist
```

Create the Nginx web directory:

```bash
sudo mkdir -p /var/www/studenthub
```

Copy the React files:

```bash
sudo cp -r /home/ec2-user/dist/* /var/www/studenthub/
```

Set ownership:

```bash
sudo chown -R nginx:nginx /var/www/studenthub
```

Set permissions:

```bash
sudo chmod -R 755 /var/www/studenthub
```

Now your React production files are available on EC2.

---

# 10. Copy Flask Backend Files from Local Machine to EC2

Open another PowerShell window.

Navigate to the project root:

```powershell
cd C:\Users\YOUR_USERNAME\OneDrive\Desktop\My-app
```

Transfer the backend directory:

```powershell
scp -i C:\Users\YOUR_USERNAME\Downloads\studenthub-key.pem -r .\backend ec2-user@<EC2_PUBLIC_IP>:/home/ec2-user/
```

Before transferring, make sure the backend directory does not contain your local virtual environment or unnecessary files.

Connect to EC2.

Create the application directory:

```bash
mkdir -p /home/ec2-user/studenthub
```

Copy backend files:

```bash
cp -r /home/ec2-user/backend/. /home/ec2-user/studenthub/
```

Check:

```bash
ls -la /home/ec2-user/studenthub
```

The backend files should now be available on EC2.

---

# 11. Configure the Flask Backend on EC2

Navigate to the backend directory:

```bash
cd /home/ec2-user/studenthub
```

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Upgrade pip:

```bash
pip install --upgrade pip
```

Install application dependencies:

```bash
pip install -r requirements.txt
```

Install Gunicorn if it is not included:

```bash
pip install gunicorn
```

Install PyMySQL if required:

```bash
pip install PyMySQL
```

Verify Gunicorn:

```bash
gunicorn --version
```

---

# 12. Configure Amazon RDS Database Connection

Your MySQL database is hosted in Amazon RDS.

The backend EC2 instance must communicate with the RDS database over port 3306.

### Step 1: Get RDS Endpoint

Open:

```text
AWS Console → RDS → Databases
```

Select your database.

Copy the endpoint.

Example:

```text
studentdatabase.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
```

### Step 2: Configure RDS Security Group

Open:

```text
EC2 → Security Groups → RDS Security Group
```

Add the inbound rule:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| MySQL/Aurora | TCP | 3306 | StudentHub-EC2-SG |

Do not allow MySQL access from the entire internet.

### Step 3: Create Backend Environment File

On EC2:

```bash
cd /home/ec2-user/studenthub
nano .env
```

Add your actual database credentials:

```env
DB_TYPE=mysql
DB_USER=admin
DB_PASSWORD=YOUR_RDS_PASSWORD
DB_HOST=YOUR_RDS_ENDPOINT
DB_PORT=3306
DB_NAME=student_management
```

Include other required application settings, such as JWT secrets, if your project uses them.

Save the file.

Protect it:

```bash
chmod 600 .env
```

### Step 4: Test RDS Connectivity

Run:

```bash
python3 -c "
import socket
s = socket.create_connection(
    ('YOUR_RDS_ENDPOINT', 3306),
    timeout=5
)
print('RDS connection successful!')
s.close()
"
```

Replace the endpoint with your actual RDS endpoint.

You should see:

```text
RDS connection successful!
```

### Step 5: Test Flask Database Connection

Activate the virtual environment:

```bash
source /home/ec2-user/studenthub/venv/bin/activate
```

Test your existing Flask database configuration and query.

Confirm that Flask can connect to Amazon RDS.

---

# 13. Test Flask Application on EC2

Navigate to the backend:

```bash
cd /home/ec2-user/studenthub
```

Activate the virtual environment:

```bash
source venv/bin/activate
```

Run the Flask application for testing:

```bash
python app.py
```

Stop the application after testing.

Make sure your application entry point is correct.

For example:

```python
app = Flask(__name__)
```

In this example, the Gunicorn application reference is:

```text
app:app
```

The first `app` represents the Python file `app.py`.

The second `app` represents the Flask application variable.

---

# 14. Configure Gunicorn

Gunicorn is a WSGI application server that runs the Flask application in production.

It receives requests and passes them to Flask.

Since Nginx and Gunicorn are running on the same EC2 instance, Gunicorn can listen on localhost.

Test Gunicorn manually:

```bash
cd /home/ec2-user/studenthub
```

Activate the virtual environment:

```bash
source venv/bin/activate
```

Start Gunicorn:

```bash
gunicorn --workers 2 --bind 127.0.0.1:5000 app:app
```

Explanation:

| Parameter | Explanation |
|---|---|
| gunicorn | Starts the Gunicorn server |
| --workers 2 | Creates two worker processes |
| --bind 127.0.0.1:5000 | Listens on local port 5000 |
| app:app | Loads the Flask application |

Open another EC2 terminal and test:

```bash
curl http://127.0.0.1:5000
```

Expected response:

```json
{
  "message": "StudentHub Free Online Learning Platform API is running",
  "status": "success"
}
```

Stop the manual Gunicorn process after testing.

---

# 15. Configure Gunicorn Using Systemd

We need Gunicorn to start automatically when EC2 starts.

Create a systemd service:

```bash
sudo nano /etc/systemd/system/studenthub.service
```

Add:

```ini
[Unit]
Description=StudentHub Flask Application
After=network.target

[Service]
User=ec2-user
Group=ec2-user

WorkingDirectory=/home/ec2-user/studenthub

EnvironmentFile=/home/ec2-user/studenthub/.env

ExecStart=/home/ec2-user/studenthub/venv/bin/gunicorn \
    --workers 2 \
    --bind 127.0.0.1:5000 \
    app:app

Restart=always

[Install]
WantedBy=multi-user.target
```

Note: If your application requires additional environment variables, include them in `.env`. Ensure the environment file uses valid systemd-compatible assignments.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Start Gunicorn:

```bash
sudo systemctl start studenthub
```

Enable automatic startup:

```bash
sudo systemctl enable studenthub
```

Check status:

```bash
sudo systemctl status studenthub
```

View logs:

```bash
sudo journalctl -u studenthub -f
```

Test the backend:

```bash
curl http://127.0.0.1:5000
```

Gunicorn should now run in the background.

---

# 16. Configure Nginx

Nginx will perform two important functions:

1. Serve the React frontend.
2. Forward API requests to the Flask backend through Gunicorn.

Create an Nginx configuration:

```bash
sudo nano /etc/nginx/conf.d/studenthub.conf
```

Add:

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/studenthub;
    index index.html;

    # React frontend
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Flask backend API
    location /api/ {

        proxy_pass http://127.0.0.1:5000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Understanding Nginx Configuration

**listen 80**

Nginx listens on HTTP port 80.

**root /var/www/studenthub**

Specifies where the React production files are stored.

**location /**

Handles frontend requests.

**try_files**

Allows React client-side routes to work correctly.

**location /api/**

Identifies requests starting with `/api/`.

**proxy_pass**

Forwards API requests to Gunicorn running on localhost port 5000.

For example:

```text
http://EC2_PUBLIC_IP/api/auth/login
```

Nginx forwards the request to:

```text
http://127.0.0.1:5000/api/auth/login
```

The `/api/` path is preserved with this proxy_pass configuration.

### Test Nginx Configuration

```bash
sudo nginx -t
```

If the configuration is successful:

```text
syntax is ok
test is successful
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable Nginx:

```bash
sudo systemctl enable nginx
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Check status:

```bash
sudo systemctl status nginx
```

---

# 17. Test the Complete Application Before Load Balancer

Open your browser.

Access:

```text
http://<EC2_PUBLIC_IP>
```

You should see the StudentHub React application.

Test frontend features:

- Student registration
- Student login
- Admin login
- Course listing
- Enrollment

Test backend:

```bash
curl http://127.0.0.1:5000
```

Test through Nginx:

```bash
curl http://localhost
```

Test API routes through Nginx using your actual API endpoint.

For example:

```bash
curl http://localhost/api/courses
```

The response depends on your application's API routes and authentication requirements.

At this stage:

- React is running through Nginx.
- Flask is running through Gunicorn.
- Nginx forwards API requests to Gunicorn.
- Flask communicates with Amazon RDS.

Your application is now deployed on one EC2 instance.

---

# 18. Configure AWS Application Load Balancer

Now we will configure an Application Load Balancer in front of the existing EC2 instance.

The ALB provides a single entry point for incoming application traffic.

### Step 1: Create ALB Security Group

Navigate to:

```text
EC2 → Security Groups → Create Security Group
```

Name:

```text
StudentHub-ALB-SG
```

Inbound rules:

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

Outbound traffic should permit communication with the registered targets.

### Step 2: Update EC2 Security Group

Navigate to:

```text
EC2 → Security Groups → StudentHub-EC2-SG
```

Update inbound rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Your public IP |
| HTTP | 80 | StudentHub-ALB-SG |

Remove the temporary public HTTP rule once ALB access has been verified.

Do not add a public inbound rule for port 5000.

### Step 3: Create Target Group

Navigate to:

```text
EC2 → Target Groups → Create Target Group
```

Configure:

| Setting | Value |
|---|---|
| Target Type | Instances |
| Target Group Name | StudentHub-TG |
| Protocol | HTTP |
| Port | 80 |
| VPC | Your EC2 VPC |
| Health Check Protocol | HTTP |
| Health Check Path | / |
| Success Codes | 200 |

Click Next.

Select your existing StudentHub EC2 instance.

Register the instance on port 80.

Create the target group.

### Step 4: Create Application Load Balancer

Navigate to:

```text
EC2 → Load Balancers → Create Load Balancer
```

Choose:

```text
Application Load Balancer
```

Configure:

| Setting | Value |
|---|---|
| Name | StudentHub-ALB |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | Your EC2 VPC |
| Availability Zones | At least two AZs |
| Security Group | StudentHub-ALB-SG |

Select subnets in at least two Availability Zones.

### Step 5: Configure Listener

Configure the listener:

```text
Protocol: HTTP
Port: 80
Default Action: Forward
Target Group: StudentHub-TG
```

Create the ALB.

For production HTTPS, request or select an SSL certificate in AWS Certificate Manager, create an HTTPS listener on port 443, and configure HTTP to redirect to HTTPS.

### Step 6: Verify Target Health

Navigate to:

```text
EC2 → Target Groups → StudentHub-TG
```

Open the Targets tab.

Your EC2 instance should show:

```text
Healthy
```

The ALB health check sends requests to Nginx on port 80, which should return HTTP 200 for `/`.

### Step 7: Access Application Through ALB

Open:

```text
EC2 → Load Balancers → StudentHub-ALB
```

Copy the DNS name.

Example:

```text
StudentHub-ALB-123456.us-east-1.elb.amazonaws.com
```

Open:

```text
http://<ALB_DNS_NAME>
```

Your StudentHub application should load through the Application Load Balancer.

---

# 19. How the Complete Request Flow Works

### Scenario 1: User Opens StudentHub

1. User opens the ALB DNS name.
2. The request reaches the Application Load Balancer.
3. ALB forwards traffic to the registered EC2 instance.
4. Nginx receives the request on port 80.
5. Nginx serves React's `index.html`.
6. Browser loads the React application.

### Scenario 2: Student Logs In

1. Student enters email and password.
2. React sends an API request:

```text
/api/auth/login
```

3. Request reaches the ALB.
4. ALB forwards it to EC2 on port 80.
5. Nginx identifies `/api/`.
6. Nginx forwards the request to:

```text
127.0.0.1:5000
```

7. Gunicorn receives the request.
8. Gunicorn passes the request to Flask.
9. Flask processes the login request.
10. Flask connects to Amazon RDS.
11. RDS returns the required information.
12. Flask generates the response.
13. Response travels back through Gunicorn, Nginx and ALB.
14. React displays the result.

---

# 20. Final Deployment Verification Checklist

### Local Machine

- [ ] React dependencies installed.
- [ ] React production build generated.
- [ ] API base URL configured correctly.
- [ ] Flask requirements file checked.
- [ ] Secrets excluded from source control.
- [ ] Backend files prepared for transfer.

### EC2

- [ ] Amazon Linux 2023 instance launched.
- [ ] SSH connectivity verified.
- [ ] Python installed.
- [ ] Nginx installed.
- [ ] React files copied.
- [ ] Flask files copied.
- [ ] Python virtual environment created.
- [ ] Python dependencies installed.
- [ ] RDS connection verified.
- [ ] Gunicorn configured.
- [ ] Systemd service enabled.
- [ ] Nginx reverse proxy configured.
- [ ] React application accessible.

### Amazon RDS

- [ ] RDS MySQL database available.
- [ ] Correct endpoint configured.
- [ ] Correct database name configured.
- [ ] RDS security group allows EC2 connectivity.
- [ ] Database connection tested.

### Application Load Balancer

- [ ] ALB created.
- [ ] ALB security group configured.
- [ ] Target group created.
- [ ] EC2 registered.
- [ ] Listener configured.
- [ ] Health check successful.
- [ ] Application accessible through ALB DNS.

---

# 21. Troubleshooting

### Nginx Is Not Starting

```bash
sudo nginx -t
sudo systemctl status nginx
sudo journalctl -u nginx -n 100
```

### Gunicorn Is Not Starting

```bash
sudo systemctl status studenthub
sudo journalctl -u studenthub -n 100
```

### React Application Not Loading

Check:

```bash
ls -la /var/www/studenthub
```

Verify:

- `index.html` exists.
- Nginx root directory is correct.
- File permissions are correct.
- Nginx is running.

### Flask API Not Working

Check:

```bash
curl http://127.0.0.1:5000
```

Check Nginx:

```bash
sudo nginx -t
```

Check Gunicorn:

```bash
sudo systemctl status studenthub
```

### RDS Connection Failed

Check:

- RDS endpoint.
- Username and password.
- Database name.
- RDS security group.
- EC2 security group.
- VPC connectivity.
- MySQL port 3306.

### ALB Target Unhealthy

Check:

- Target group port is 80.
- Health check path is `/`.
- Nginx is running.
- EC2 security group allows traffic from ALB security group.
- ALB and EC2 have compatible VPC/subnet connectivity.
- Nginx returns HTTP 200 for the health check.

---

# 22. Create an AMI from the Configured EC2

After successfully deploying and testing StudentHub, you can create an Amazon Machine Image (AMI).

An AMI is a reusable image of your EC2 instance that can be used to launch additional EC2 instances.

### Steps

1. Navigate to EC2 → Instances.
2. Select StudentHub-Application.
3. Select Actions.
4. Select Image and templates.
5. Select Create image.
6. Enter the image name:

```text
StudentHub-Application-AMI
```

7. Add a description.
8. Review the storage configuration.
9. Click Create image.

Navigate to:

```text
EC2 → AMIs
```

Wait until the AMI becomes Available.

You can now launch another EC2 instance using this AMI.

**Important:** The AMI contains your application and server configuration, not your RDS database contents. RDS remains a separate shared database. Protect the AMI and snapshots because they may contain application configuration or secrets.

---

# 23. Future Enhancement: Auto Scaling Group

After creating an AMI, you can introduce EC2 Auto Scaling.

### Future Architecture

```text
                   USERS
                     |
                     v
           APPLICATION LOAD BALANCER
                     |
                     v
                 TARGET GROUP
                     |
           +---------+---------+
           |         |         |
           v         v         v
         EC2-1     EC2-2     EC2-3
           |         |         |
           +---------+---------+
                     |
                     v
                AMAZON RDS
                  MYSQL
```

### Implementation Steps

1. Create an AMI from your working EC2.
2. Create a Launch Template using the AMI.
3. Select the EC2 instance type.
4. Configure the EC2 security group.
5. Create an Auto Scaling Group.
6. Select at least two Availability Zones.
7. Attach the existing target group.
8. Configure desired, minimum and maximum capacity.
9. Configure scaling policies.
10. Test instance replacement and scaling.

Example configuration:

| Setting | Value |
|---|---:|
| Minimum Capacity | 1 |
| Desired Capacity | 2 |
| Maximum Capacity | 3 |

**Important:** Your application must be stateless across EC2 instances. Use shared storage for uploaded files and shared session storage if necessary. Also review JWT secret consistency and database connection capacity before scaling.

---

# 24. AWS Services Used in This Project

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts React and Flask |
| Amazon RDS | Managed MySQL database |
| Application Load Balancer | Distributes incoming HTTP/HTTPS traffic |
| Target Group | Registers EC2 targets |
| Security Groups | Controls network traffic |
| AMI | Creates reusable EC2 images |
| Auto Scaling Group | Automatically adjusts EC2 capacity |
| AWS Certificate Manager | Manages SSL/TLS certificates |
| Amazon CloudWatch | Monitors AWS resources |

---

# 25. Conclusion

StudentHub demonstrates the deployment of a complete full-stack application on AWS.

The project starts with React and Flask source code on a local Windows machine.

The frontend production build and backend source files are transferred to an Amazon EC2 instance.

Nginx serves the React frontend and acts as a reverse proxy for API requests.

Gunicorn runs the Flask backend application.

Amazon RDS provides managed MySQL database storage.

An Application Load Balancer provides a single entry point for incoming user requests and forwards traffic to the EC2 instance.

Finally, an AMI can be created to launch additional application instances and prepare the infrastructure for Auto Scaling.

This project provides hands-on experience with:

- Full-stack application deployment.
- Windows-to-Linux file transfer.
- Linux server administration.
- Python virtual environments.
- Gunicorn application server.
- Nginx web server and reverse proxy.
- Amazon EC2.
- Amazon RDS.
- Application Load Balancer.
- Target Groups.
- Security Groups.
- Amazon Machine Images.
- Auto Scaling Groups.

**Project: StudentHub – Free Online Learning Platform**

**Deployment Platform: Amazon Web Services (AWS)**
>>>>>>> origin1/main
