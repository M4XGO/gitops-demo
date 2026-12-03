FROM python:3.10-slim
WORKDIR /app
COPY app.py ./
# Flask 1.1.1 (2019) ne démarre pas avec Jinja2 3.x : on fige les dépendances de l'époque
RUN pip install flask==1.1.1 "jinja2<3.0" "itsdangerous<2.0" "werkzeug<2.0" "markupsafe<2.1"
EXPOSE 5000
CMD ["python", "app.py"]
