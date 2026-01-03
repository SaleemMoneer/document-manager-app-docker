FROM python:3.11-slim
WORKDIR /app
COPY src/ /app/
RUN pip install firebase-admin
CMD ["python", "document_manager_app.py"]
