# alx_travel_app_0x03

## Background Task Management with Celery and Email Notifications

This project uses **Celery** with **RabbitMQ** as the message broker to handle background tasks, such as sending booking confirmation emails asynchronously.

### Celery & RabbitMQ Setup

1. **Install RabbitMQ** (locally or use a cloud instance):

   - [RabbitMQ Downloads](https://www.rabbitmq.com/download.html)
   - Start the RabbitMQ server before running Celery workers.

2. **Install dependencies** (if not already in `requirement.txt`):

   ```bash
   pip install celery
   pip install django-celery-results
   ```

3. **Celery Configuration**

   - See `alx_travel_app/settings.py` for `CELERY_BROKER_URL` and related settings.
   - The default broker URL is set to `amqp://localhost` for RabbitMQ. You can override via environment variables.
   - Celery app is initialized in `alx_travel_app/celery.py` and loaded in `alx_travel_app/__init__.py`.

4. **Running Celery Worker**
   ```bash
   celery -A alx_travel_app worker --loglevel=info
   ```

### Email Notification Task

When a booking is created, a background task is triggered to send a confirmation email using Django's email backend.

**Configure email backend** in your environment or in `settings.py`:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'  # or console for dev
DEFAULT_FROM_EMAIL = 'no-reply@alxtravel.local'
```

**Task location:** `listings/tasks.py`

**Trigger:** The task is called asynchronously in `BookingViewSet.create()` using `send_payment_confirmation_email.delay(booking.id)`.

### Testing

1. Start RabbitMQ and Celery worker as above.
2. Run the Django server:
   ```bash
   python alx_travel_app/manage.py runserver
   ```
3. Create a booking via the API (`/api/bookings/`).
4. Check your email backend (console, SMTP, etc.) for the confirmation email.

---
