🐍 Python Docker Hello World

This project demonstrates how to run a simple Python application inside a Docker container.

The application prints:

Hello World from Docker!
📦 Project Structure
python-docker-app/
│
├── app.py
├── Dockerfile
└── README.md
🚀 How to Run This Project
✅ Prerequisites

Make sure you have installed:

Docker

Git (optional, for cloning)

You can verify Docker installation:

docker --version
🛠 Step 1: Clone the Repository

If you are cloning from GitHub:

git clone https://github.com/your-username/python-docker-app.git
cd python-docker-app

Or simply navigate into the project folder if already downloaded.

🏗 Step 2: Build the Docker Image

Run the following command inside the project directory:

docker build -t python-hello .
What this does:

Reads the Dockerfile

Pulls the Python base image (if not available locally)

Copies app.py into the container

Creates a Docker image named python-hello

▶️ Step 3: Run the Container
docker run python-hello
Expected Output:
Hello World from Docker!

After printing the message, the container will automatically stop.

🧠 What Happens Behind the Scenes (Computational Understanding)

This section explains what Docker is doing internally.

🔹 1. Image Creation (docker build)

When you run:

docker build -t python-hello .

Docker performs these steps:

Reads the Dockerfile

Pulls the base image python:3.11-slim from Docker Hub

Creates layers:

Linux OS layer

Python runtime layer

Working directory layer

Copies your app.py file

Stores the final image locally

Docker images are built using layered architecture. Each instruction in the Dockerfile creates a new layer.

This makes builds:

Efficient

Cacheable

Reproducible

🔹 2. Container Creation (docker run)

When you run:

docker run python-hello

Docker:

Creates a container from the image

Adds a writable layer on top

Allocates system resources:

CPU

Memory

Network namespace

File system isolation

Executes the default command:

python app.py

The Python interpreter runs inside the container and prints the output.

Once execution finishes:

The process ends

The container stops

🔹 3. Key Concepts
🧱 Image

A read-only template containing:

OS

Python runtime

Your application code

Think of it as a blueprint.

📦 Container

A running instance of an image.

It is:

Isolated

Lightweight

Shares host OS kernel

Not a virtual machine

🔄 Why Use Docker?

Without Docker:

Depends on your local Python version

May break on another machine

“Works on my machine” problem

With Docker:

Same environment everywhere

Controlled dependencies

Portable

Reproducible

🧪 Verify Containers

To see all containers:

docker ps -a

To remove stopped containers:

docker rm <container_id>
🧹 Optional: Remove Image
docker rmi python-hello
📚 Technologies Used

Python 3.11

Docker

Linux (Debian Slim base image)
