# notebook-microservices
/notebook-microservices
  /api-gateway
  /auth-service         # только аутентификация, JWT, refresh tokens
  /user-service         # CRUD профиля, поиск, смена пароля
  /notebook-service     # CRUD книг, глав (flat дерево), заметок, sharing
  /notification-orchestrator  # слушает события, шлёт в email/telegram очереди
  /email-notification   # слушает email-очередь
  /telegram-notification # слушает telegram-очередь
  /deploy/docker-compose.yml
  /docs
  README.md
