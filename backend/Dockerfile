FROM python:3.13-slim
ENV PYTHONUNBUFFERED=1

WORKDIR /code

COPY requirements.txt .

RUN python -m pip install -r requirements.txt

COPY . .