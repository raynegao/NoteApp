FROM python:3.11-slim

WORKDIR /app

# iputils-ping so the admin "test the server" tool can actually ping a host.
RUN apt-get update && apt-get install -y --no-install-recommends iputils-ping \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . /app

# Keep copied source readable and owned by root, even if a local file is private.
RUN chmod -R u=rwX,go=rX /app \
    && useradd --system --no-create-home --user-group notesapp \
    && install -d -o notesapp -g notesapp -m 0750 /var/log/notesapp \
    && install -o notesapp -g notesapp -m 0640 /dev/null /var/log/notesapp/app.log

USER notesapp

EXPOSE 5000

CMD ["sh", "-c", "python migrate_comments.py && exec python app.py"]
