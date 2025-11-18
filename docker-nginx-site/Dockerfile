# Используем официальный образ Nginx
FROM nginx:alpine

# Удаляем дефолтный HTML-файл Nginx
RUN rm /usr/share/nginx/html/index.html

# Копируем наш HTML-файл в директорию Nginx
COPY index.html /usr/share/nginx/html/

# Открываем порт 80 для доступа к веб‑серверу
EXPOSE 80

# Команда по умолчанию — запуск Nginx
CMD ["nginx", "-g", "daemon off;"]