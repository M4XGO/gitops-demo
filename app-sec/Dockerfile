# Dockerfile app-sec (durci)
# Étape 1 : installation de Flask dans un virtualenv
FROM python:3.13-alpine AS build
RUN python -m venv /venv \
    && /venv/bin/pip install --no-cache-dir flask==3.1.3 \
    && /venv/bin/pip uninstall -y pip

# Étape 2 : image finale sans pip, en utilisateur non-root
FROM python:3.13-alpine
RUN apk upgrade --no-cache \
    && rm -rf /usr/local/lib/python3.13/site-packages/pip* /usr/local/bin/pip* \
    && adduser -D -u 10001 app
COPY --from=build /venv /venv
WORKDIR /app
COPY app.py ./
USER 10001:10001
EXPOSE 5000
CMD ["/venv/bin/python", "app.py"]
