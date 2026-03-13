FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install flask gunicorn    # ← Bug #4 fix: added gunicorn
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
# ↑ Bug #4 fix: use gunicorn instead of Flask dev server
