# ============================================================================
# Agent Commerce - Backend + Frontend Dockerfile
# ============================================================================
# Expects frontend to be pre-built and copied to ./static/ before build
# Use deploy.sh which handles the frontend build automatically
# ============================================================================

FROM python:3.9-slim-bullseye

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    git \
    libopenblas-dev \
    liblapack-dev \
    libx11-dev \
    libgl1 \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender1 \
    libgomp1 \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Verify cmake version
RUN cmake --version

# Upgrade pip and install setuptools with pkg_resources support
RUN pip install --no-cache-dir --upgrade pip wheel
RUN pip install --no-cache-dir 'setuptools<71'

# Install dlib (uses system cmake)
RUN pip install --no-cache-dir dlib==19.24.0

# Install face-recognition-models first (required by face-recognition)
RUN pip install --no-cache-dir git+https://github.com/ageitgey/face_recognition_models

# Install face-recognition
RUN pip install --no-cache-dir face-recognition==1.3.0

# Verify face_recognition imports correctly
RUN python -c "import face_recognition; print('face_recognition OK')"

# Install remaining dependencies
COPY requirements-final.txt .
RUN pip install --no-cache-dir -r requirements-final.txt

# Ensure setuptools<71 is available for face_recognition_models at runtime (pkg_resources)
RUN pip install --no-cache-dir 'setuptools<71'

# Final verification that face_recognition works
RUN python -c "import face_recognition; print('✅ face_recognition final check OK')"

# Copy application code
COPY app/ ./app/

# Copy pre-built frontend (built by deploy.sh)
COPY static/ ./static/

# Create non-root user for security
RUN useradd --create-home --shell /bin/bash appuser && \
    chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

# Run the application
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
