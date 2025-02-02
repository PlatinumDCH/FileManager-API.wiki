```
cd /root
celery -A services.main.tasks worker --loglevel=info -Q email_verification
celery -A services.main.tasks worker --loglevel=info -Q password_reset```