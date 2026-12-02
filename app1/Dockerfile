# Docker hardened image - python 3.15
FROM dhi.io/python:3-alpine3.23-dev

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

RUN mkdir /app
RUN mkdir /var/www && chown nonroot:nonroot /var/www

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade -r requirements.txt

COPY .. .

USER nonroot
