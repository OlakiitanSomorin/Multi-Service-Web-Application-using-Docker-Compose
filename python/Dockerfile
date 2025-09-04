# Base Image
FROM python:3.9

# Maintainer Information
LABEL maintainer="saoumya@example.com"

# Set Working Directory
WORKDIR /app

# Copy Application Code
COPY app.py .

# Install Flask
RUN pip install flask

# Expose Application Port
EXPOSE 5000

# Run Application
CMD ["python", "app.py"]
