# Local Testing Guide for JupyterHub Upgrades

## Quick Local Testing Setup (5 minutes!)

### 1. Create Test Branch
```bash
git checkout -b test-upgrade-local
```

### 2. Swap to Dummy Authentication

Edit `jupyterhub_config.py`:
```python
# Comment out Raven auth (around lines 160-164)
#c.JupyterHub.authenticator_class = RavenAuthenticator
#c.RavenAuthenticator.description = "Computer Laboratory JupyterHub"
#c.RavenAuthenticator.long_description = "Welcome to the Computer Laboratory Jupyterhub server. This is a resource for students taking the courses taught by the University of Cambridge Computer Laboratory provided for specific courses and is not intended as a general purpose server."
#c.RavenAuthenticator.login_logo="/usr/local/lib/python3.8/dist-packages/raven_auth/files/origami-camel.png"
#c.RavenAuthenticator.ssl=True

# Uncomment dummy auth (lines 166-167)
c.JupyterHub.authenticator_class = 'dummyauthenticator.DummyAuthenticator'
c.DummyAuthenticator.password = ""  # Empty password = any password works
```

### 3. Create Self-Signed Certificates for Local Testing

```bash
# Create secrets directory
mkdir -p secrets

# Generate self-signed certificate (one command!)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout secrets/jupyterhub.key \
    -out secrets/jupyterhub.crt \
    -subj "/CN=localhost"

# Copy for proxy too
mkdir -p letsencrypt
cp secrets/jupyterhub.crt letsencrypt/cert.pem
cp secrets/jupyterhub.key letsencrypt/privkey.pem
```

### 4. Create Minimal secrets/oauth.env

```bash
echo "OAUTH_CALLBACK_URL=https://localhost/hub/oauth_callback" > secrets/oauth.env
```

### 5. Update Local Configuration

Edit `nbgrader.env` for local testing:
```bash
# Use local paths
COURSE_HOME=/tmp/course_files
COURSE_NAME=TestCourse
INSTRUCTOR_UID=1000  # Your local user ID (run `id -u`)
INSTRUCTOR_GID=1000  # Your local group ID (run `id -g`)
STUDENT_UID=40000
STUDENT_GID=40000
```

Create the course directory:
```bash
sudo mkdir -p /tmp/course_files
sudo chown $USER:$USER /tmp/course_files
```

### 6. Local Data Directory Setup

```bash
# Create local data directory
sudo mkdir -p /local/data/jupyterhub_data
sudo chown $USER:$USER /local/data/jupyterhub_data

# Note: The data directory path is configurable via JUPYTERHUB_DATA_DIR in .env
# Default: /local/data/jupyterhub_data
```

## Testing Different JupyterHub Versions

### Test Current Version (1.5.1)
```bash
# Ensure .env has current version
echo "JUPYTERHUB_VERSION=1.5.1" >> .env

# Build and run
make build
docker-compose up -d

# Check it works
open https://localhost  # Accept self-signed cert warning
# Login with any username/password
```

### Test Upgrade to 4.0.2
```bash
# Stop current version
docker-compose down

# Update version in .env
sed -i 's/JUPYTERHUB_VERSION=1.5.1/JUPYTERHUB_VERSION=4.0.2/' .env

# Rebuild with new version
make build
docker-compose up -d

# Test functionality
open https://localhost
```

### Test NBGrader Functionality
```bash
# Login as instructor (any username works with dummy auth)
# Navigate to Control Panel -> Services -> formgrader
# Verify it loads properly (critical test for 4.1+ compatibility)
```

## Testing Without TLS (Even Easier)

If you want to skip certificates entirely, modify `docker-compose.yml`:

```yaml
# In the 'chp' service, comment out SSL lines:
chp:
  # ... other config
  ports:
    - "8000:8000"  # Change from 443:8000
    # - "80:8010"   # Comment out redirect
  command:
    - configurable-http-proxy
    - '--default-target'
    - 'http://jupyterhub:8080/'
    - '--error-target'
    - 'http://jupyterhub:8080'
    # Comment out SSL options:
    # - '--ssl-key'
    # - '/ssl.key'
    # - '--ssl-cert'
    # - '/ssl.cert'
    - '--api-ip'
    - '0.0.0.0'
    - '--api-port'
    - '8081'
  # volumes:  # Comment out certificate volumes
  #   - './letsencrypt/cert.pem:/ssl.cert'
  #   - './letsencrypt/privkey.pem:/ssl.key'
```

Then access via: `http://localhost:8000`

## Cleanup After Testing

```bash
# Stop containers
docker-compose down

# Remove test volumes (optional)
docker volume rm jupyterhub-data jupyterhub-db-data jupyterhub-nbgdb-data

# Switch back to main branch
git checkout minor-upgrade
git branch -D test-upgrade-local

# Clean up test directories (use actual JUPYTERHUB_DATA_DIR value if changed)
sudo rm -rf /tmp/course_files /local/data/jupyterhub_data
```

## Testing Checklist

- [ ] JupyterHub starts successfully
- [ ] Can login with dummy auth
- [ ] Can spawn notebook server
- [ ] Notebook server loads properly
- [ ] NBGrader formgrader interface works
- [ ] Can create/edit notebooks
- [ ] Can stop/start servers
- [ ] Admin panel accessible (login as admin user)

## Quick Version Comparison Test

```bash
#!/bin/bash
# test-versions.sh

versions=("1.5.1" "3.1.1" "4.0.2" "5.2.0")

for version in "${versions[@]}"; do
    echo "Testing JupyterHub $version..."
    
    # Update version
    sed -i "s/JUPYTERHUB_VERSION=.*/JUPYTERHUB_VERSION=$version/" .env
    
    # Build and test
    make build
    docker-compose up -d
    
    echo "Version $version running at https://localhost"
    echo "Press Enter to test next version..."
    read
    
    docker-compose down
done
```

The whole local testing setup takes about 5-10 minutes, and you can easily test multiple versions back-to-back!