# Service A Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r --no-cache-dir requirements.txt

COPY . .

RUN useradd -m serviceauser

USER serviceauser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
