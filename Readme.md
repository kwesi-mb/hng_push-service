Push Notification Service
Consumer service that processes push notifications from RabbitMQ queue and sends them via Firebase Cloud Messaging.
Features

✅ Consumes messages from push.queue
✅ Fetches user data from User Service
✅ Fetches template data from Template Service
✅ Renders template variables
✅ Sends push notifications via Firebase FCM
✅ Retry mechanism with exponential backoff
✅ Dead Letter Queue (DLQ) for failed messages
✅ Status updates to User Service
✅ Simulated mode (when Firebase not configured)

Configuration
Environment Variables
Create a .env file with the following variables:
env# API Key for service-to-service authentication
USER_SERVICE_API_KEY=API_KEY_PUSH_SERVICE_456

# RabbitMQ Configuration
RABBITMQ_USER=guest
RABBITMQ_PASS=guest
RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672

# External Services
USER_SERVICE_BASE_URL=http://user-service:8081
TEMPLATE_SERVICE_BASE_URL=http://template-service:8082

# Queue Name
PUSH_QUEUE_NAME=push.queue

# Firebase (Optional)
FIREBASE_CREDENTIALS_PATH=/app/firebase-credentials.json
Firebase Setup
Option 1: With Firebase (Production)

Create Firebase Project:

Go to Firebase Console
Create new project or use existing


Generate Service Account Key:

Project Settings → Service Accounts
Click "Generate New Private Key"
Download JSON file


Add to Service:

bash   # Copy credentials to push-service directory
   cp ~/Downloads/your-project-firebase-adminsdk-xxxxx.json \
      push-service/firebase-credentials.json

Update docker-compose.yml:

yaml   push-service:
     volumes:
       - ./push-service/firebase-credentials.json:/app/firebase-credentials.json:ro
Option 2: Without Firebase (Development/Testing)
If Firebase credentials are not found, the service will run in simulation mode:

Push notifications will be logged to console
No actual notifications sent
All other functionality works normally
Useful for testing message flow without Firebase

Message Format
The service expects messages in this format:
json{
  "notification_id": "uuid-string",
  "user_id": "user-uuid",
  "template_code": "template_name",
  "variables": {
    "name": "John Doe",
    "link": "https://example.com/action",
    "meta": {
      "key": "value"
    }
  },
  "priority": 8,
  "retry_count": 0
}
Template Variables
Templates support variable substitution using {{variable}} syntax:
Template Example:
json{
  "title": "Hello {{name}}!",
  "body": "You have a new message. Click {{link}} to view.",
  "image_url": "https://example.com/image.png"
}
Variables:
json{
  "name": "John Doe",
  "link": "https://example.com/messages/123"
}
Rendered Result:
Title: "Hello John Doe!"
Body: "You have a new message. Click https://example.com/messages/123 to view."
Retry Strategy
AttemptDelayAction1ImmediateFirst attempt21 minuteFirst retry after 60s35 minutesSecond retry after 300s415 minutesThird retry after 900sFailed-Move to Dead Letter Queue
Retry Queues
The service creates temporary retry queues:

push.retry.60 - 1 minute TTL
push.retry.300 - 5 minutes TTL
push.retry.900 - 15 minutes TTL

Messages expire and return to main queue automatically.
Running the Service
With Docker Compose
bash# Start all services
docker-compose up -d

# View logs
docker-compose logs -f push-service

# Restart service
docker-compose restart push-service
Standalone (for development)
bash# Install dependencies
pip install -r requirements.txt

# Set environment variables
export RABBITMQ_HOST=localhost
export RABBITMQ_PORT=5672
export RABBITMQ_USER=guest
export RABBITMQ_PASS=guest
export USER_SERVICE_BASE_URL=http://localhost:8081
export TEMPLATE_SERVICE_BASE_URL=http://localhost:8082
export USER_SERVICE_API_KEY=API_KEY_PUSH_SERVICE_456
export PUSH_QUEUE_NAME=push.queue

# Run consumer
python consumer.py
API Integration
Fetching User Data
httpGET http://user-service:8081/api/v1/users/{user_id}
Headers:
  X-Service-API-Key: API_KEY_PUSH_SERVICE_456
Expected Response:
json{
  "success": true,
  "data": {
    "id": "user-uuid",
    "name": "John Doe",
    "email": "john@example.com",
    "push_token": "ExponentPushToken[xxxxx]",
    "preferences": {
      "email": true,
      "push": true
    }
  }
}
Fetching Template Data
httpGET http://template-service:8082/api/v1/templates/{template_code}
Headers:
  X-Service-API-Key: API_KEY_PUSH_SERVICE_456
Expected Response:
json{
  "success": true,
  "data": {
    "code": "welcome_push",
    "title": "Welcome {{name}}!",
    "body": "Click {{link}} to get started",
    "image_url": "https://example.com/welcome.png"
  }
}
Updating Status
httpPOST http://user-service:8081/api/v1/push/status/
Headers:
  X-Service-API-Key: API_KEY_PUSH_SERVICE_456
Content-Type: application/json

{
  "notification_id": "uuid",
  "status": "delivered",
  "timestamp": "2025-01-01T12:00:00Z"
}
Monitoring
Log Output
Normal Operation:
2025-01-01 12:00:00 - __main__ - INFO - Processing notification: notif-123 (attempt 1/4)
2025-01-01 12:00:01 - __main__ - INFO - User data fetched for user_id: user-456
2025-01-01 12:00:02 - __main__ - INFO - Template data fetched for template_code: welcome_push
2025-01-01 12:00:03 - __main__ - INFO - Push notification sent successfully: message-id-xyz
2025-01-01 12:00:04 - __main__ - INFO - Push notification delivered successfully: notif-123
Retry Scenario:
2025-01-01 12:00:00 - __main__ - INFO - Processing notification: notif-123 (attempt 1/4)
2025-01-01 12:00:03 - __main__ - ERROR - Error sending push notification: Invalid device token
2025-01-01 12:00:03 - __main__ - INFO - Message scheduled for retry 1/3 in 60s: notif-123
Failure Scenario:
2025-01-01 12:15:00 - __main__ - INFO - Processing notification: notif-123 (attempt 4/4)
2025-01-01 12:15:03 - __main__ - ERROR - Error sending push notification: Invalid device token
2025-01-01 12:15:03 - __main__ - WARNING - Message moved to DLQ: notif-123 - Reason: Max retries exceeded
2025-01-01 12:15:03 - __main__ - ERROR - Push delivery failed after 3 attempts: notif-123
RabbitMQ Management
Access RabbitMQ Management UI: http://localhost:15672 (guest/guest)
Metrics to monitor:

push.queue length
Message rate (messages/second)
Consumer count
Unacknowledged messages

Troubleshooting
Issue: Consumer not receiving messages
Check:
bash# Verify queue exists
docker exec rabbitmq rabbitmqctl list_queues

# Check consumer connection
docker exec rabbitmq rabbitmqctl list_consumers

# View logs
docker-compose logs push-service
Issue: Firebase initialization failed
Check:
bash# Verify credentials file exists
docker exec push-service ls -la /app/firebase-credentials.json

# Check file content is valid JSON
docker exec push-service cat /app/firebase-credentials.json | head
Solution:

Ensure firebase-credentials.json is valid
Check volume mount in docker-compose.yml
Verify file permissions

Issue: Cannot connect to User/Template Service
Check:
bash# Test connectivity
docker exec push-service curl http://user-service:8081/health
docker exec push-service curl http://template-service:8082/health

# Verify network
docker network inspect stage4-notification-system_notification-network
Solution:

Ensure services are running: docker-compose ps
Check service names match configuration
Verify all services on same network

Issue: Messages going to DLQ immediately
Common causes:

User not found (invalid user_id)
Template not found (invalid template_code)
Missing push_token
User disabled push notifications

Check logs:
bashdocker-compose logs push-service | grep ERROR
Performance
Throughput

Single instance: ~100 notifications/minute
Multiple instances: Linear scaling
Recommended: 2-5 instances for 1000+ notifications/minute

Scaling
yaml# docker-compose.yml
push-service:
  deploy:
    replicas: 3  # Run 3 instances
Or with Docker Swarm:
bashdocker service scale push-service=3
Testing
Manual Test
python# test_push.py
import pika
import json
import uuid

# Connect to RabbitMQ
connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost')
)
channel = connection.channel()

# Create test message
message = {
    "notification_id": str(uuid.uuid4()),
    "user_id": "your-user-id",
    "template_code": "welcome_push",
    "variables": {
        "name": "Test User",
        "link": "https://example.com/test"
    },
    "priority": 8,
    "retry_count": 0
}

# Publish to queue
channel.basic_publish(
    exchange='',
    routing_key='push.queue',
    body=json.dumps(message)
)

print("Test message sent!")
connection.close()
Run Test
bashpython test_push.py
Security

✅ API key authentication for service-to-service calls
✅ Non-root user in Docker container
✅ Read-only Firebase credentials mount
✅ No sensitive data in logs
✅ Environment variables for configuration

Dependencies

pika - RabbitMQ client
requests - HTTP client
firebase-admin - Firebase SDK
python-json-logger - Structured logging

Project Structure
push-service/
├── consumer.py              # Main consumer logic
├── requirements.txt         # Python dependencies
├── Dockerfile              # Container configuration
├── .env.example            # Environment template
├── .env                    # Actual config (gitignored)
├── firebase-credentials.json  # Firebase key (gitignored)
└── README.md              # This file
Support
For issues or questions:

Check logs: docker-compose logs push-service
Check RabbitMQ queues
Verify Firebase configuration
Test service connectivity
Review message format