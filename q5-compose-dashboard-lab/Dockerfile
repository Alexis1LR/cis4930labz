# Use the official Python 3.12 slim image as the base
FROM python:3.12-slim

# Set the working directory inside the container
WORKDIR /app

# Copy only requirements first to leverage Docker's build cache
COPY requirements.txt .

# Install the Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code into the container
COPY . .

# Set the environment variable for the port
ENV PORT=8080

# Inform Docker that the container listens on port 8080
EXPOSE 8080

# Command to start the Flask application
CMD ["python", "app.py"]
