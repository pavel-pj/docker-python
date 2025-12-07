FROM python:3.6-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    g++ \
    libpq-dev \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*


COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd -m -u 1000 app && \
    chown -R app:app /app

USER app

ENV FLASK_APP=src/app.py
ENV PYTHONPATH=app:$PYTHONPATH

EXPOSE 8000

CMD sh -c "python setup.py && flusk run --host=0.0.0.0. --port=8000"