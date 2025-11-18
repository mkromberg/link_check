# Plan A: Docker Compose Setup for MkDocs Site with Nginx

## Objective

Create a Docker Compose setup that:
- Mounts MkDocs source files at runtime (not baked into the image)
- Builds the MkDocs site using a builder container
- Serves the built site using Nginx for optimal performance
- Supports the complex monorepo structure in `dyalog-docs/`

## Architecture Overview

### Three-Container Approach

1. **Builder Container** (mkdocs-builder)
   - Based on official Python image
   - Installs MkDocs and all required plugins
   - Watches source files and rebuilds on changes (development mode)
   - One-shot build mode for production
   - Outputs built site to shared volume

2. **Web Server Container** (nginx)
   - Based on official Nginx image
   - Serves static files from shared volume
   - Custom nginx.conf for optimal static file serving
   - Handles caching headers

3. **Shared Volume**
   - Named volume or bind mount for the built site
   - Builder writes to it, Nginx reads from it
   - Ensures clean separation of concerns

### Directory Structure

```
docker/
├── docker-compose.yml          # Main orchestration file
├── docker-compose.dev.yml      # Development overrides
├── mkdocs/
│   ├── Dockerfile              # MkDocs builder image
│   └── requirements.txt        # Python dependencies for MkDocs
└── nginx/
    ├── Dockerfile              # Nginx image (if customisation needed)
    └── nginx.conf              # Nginx configuration
```

## Implementation Phases

### Phase 1: MkDocs Builder Container

**Goal**: Create a container that can build the MkDocs site from mounted source.

**Tasks**:
1. Create `docker/mkdocs/Dockerfile`
   - Base: `python:3.12-slim`
   - Install MkDocs and required plugins
   - Set working directory
   - Define build command as entrypoint

2. Create `docker/mkdocs/requirements.txt`
   - Extract from `dyalog-docs/mkdocs.yml` plugins:
     - mkdocs-material
     - mkdocs-macros-plugin
     - mkdocs-monorepo-plugin
     - mkdocs-minify-plugin
     - mkdocs-caption
     - Any other dependencies

3. Create test script for builder
   - Build the Docker image
   - Run with dyalog-docs mounted
   - Verify site/ directory is created
   - Check for build errors

**Testing Strategy**:
```bash
# Build the image
cd docker/mkdocs
docker build -t mkdocs-builder:test .

# Test build with mounted source
docker run --rm \
  -v "$(pwd)/../../dyalog-docs:/docs:ro" \
  -v "$(pwd)/test-output:/site" \
  mkdocs-builder:test \
  mkdocs build -d /site

# Verify output
ls test-output/index.html
# Clean up
rm -rf test-output
```

**Success Criteria**:
- Image builds without errors
- MkDocs successfully builds the site from mounted source
- Output directory contains index.html and expected structure
- No errors about missing plugins or dependencies

### Phase 2: Nginx Web Server Container

**Goal**: Create an Nginx container optimised for serving static MkDocs sites.

**Tasks**:
1. Create `docker/nginx/nginx.conf`
   - Configure for static file serving
   - Set appropriate cache headers
   - Configure index.html as default
   - Handle 404 errors gracefully

2. Decide on Dockerfile approach
   - Option A: Use official nginx:alpine directly (preferred)
   - Option B: Create custom Dockerfile if special config needed

3. Create test script for nginx
   - Use simple test HTML files
   - Check cache headers
   - Test 404 handling

**Testing Strategy**:
```bash
# Create test content
mkdir -p docker/nginx/test-site
echo "<h1>Test</h1>" > docker/nginx/test-site/index.html

# Run nginx with test config
docker run --rm \
  -v "$(pwd)/docker/nginx/nginx.conf:/etc/nginx/nginx.conf:ro" \
  -v "$(pwd)/docker/nginx/test-site:/usr/share/nginx/html:ro" \
  -p 8080:80 \
  nginx:alpine

# Test in another terminal
curl -I http://localhost:8080/

# Clean up
docker stop <container-id>
rm -rf docker/nginx/test-site
```

**Success Criteria**:
- Nginx serves static files correctly
- Cache headers present (Cache-Control, ETag)
- 404 errors handled appropriately
- Performance is acceptable (baseline measurement)

### Phase 3: Docker Compose Integration

**Goal**: Orchestrate builder and nginx containers with proper volume management.

**Tasks**:
1. Create `docker/docker-compose.yml`
   - Define mkdocs-builder service
   - Define nginx service
   - Define shared volume for site output
   - Set up networks (if needed)
   - Configure dependencies (nginx depends on builder)

2. Create `docker/docker-compose.dev.yml`
   - Override for development mode
   - Enable watch mode for builder
   - Mount source as read-only
   - Different port mapping if needed

3. Add convenience scripts/commands
   - Build command
   - Up command for production
   - Dev command for development
   - Down command for cleanup

**Testing Strategy**:
```bash
# Build all images
cd docker
docker-compose build

# Start in production mode (one-shot build)
docker-compose up -d
# Wait for build to complete
docker-compose logs -f mkdocs-builder
# Once complete, test nginx
curl http://localhost:8080/

# Stop and clean up
docker-compose down

# Start in development mode
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up
# Make a change to dyalog-docs/docs/index.md
# Verify rebuild triggered
# Verify changes visible in browser
```

**Success Criteria**:
- All containers start without errors
- Builder completes successfully
- Nginx serves the built site
- Volume sharing works correctly
- Development mode rebuilds on file changes
- Services restart correctly after docker-compose down/up

### Phase 4: Refinement and Optimisation

**Goal**: Polish the setup for production use and add quality-of-life improvements.

**Tasks**:
1. Optimise build times
   - Multi-stage Dockerfile if beneficial
   - Layer caching strategies
   - Minimise image sizes

2. Add health checks
   - Builder: Check if site/ exists and is recent
   - Nginx: HTTP health check endpoint

3. Add documentation
   - README.md in docker/ directory
   - Usage examples
   - Troubleshooting guide

4. Security hardening
   - Run containers as non-root where possible
   - Read-only mounts where applicable
   - Network isolation

5. Add Makefile or script for common operations
   - `make build` - Build images
   - `make up` - Start production
   - `make dev` - Start development mode
   - `make down` - Stop and clean up
   - `make logs` - View logs

**Testing Strategy**:
```bash
# Test all convenience commands
make build
make up
curl http://localhost:8080/
make logs
make down

# Test development workflow
make dev
# Edit a file
# Verify auto-rebuild
# Verify changes appear
make down

# Test health checks
docker-compose ps
# Verify health status shows as healthy

# Security checks
docker-compose exec nginx whoami  # Should not be root
docker-compose exec mkdocs-builder whoami  # Should not be root
```

**Success Criteria**:
- Build times are reasonable (< 30 seconds for rebuild)
- Health checks work and report correctly
- Documentation is clear and complete
- Security best practices followed
- Convenience commands work reliably
- Images are reasonably sized

## Testing Strategy Summary

### Unit Testing (Per Container)
- Test each container independently
- Verify core functionality
- Use temporary directories for output
- Clean up after each test

### Integration Testing (Docker Compose)
- Test container orchestration
- Verify volume sharing
- Test service dependencies
- Verify network connectivity

### End-to-End Testing
- Build complete stack
- Access via browser/curl
- Verify full MkDocs site renders correctly
- Test navigation, search, all features
- Performance testing

### Development Workflow Testing
- Test hot-reload functionality
- Verify file watching works
- Test error handling (invalid markdown, etc.)
- Verify logs are accessible

## Potential Issues and Mitigations

### Issue 1: MkDocs Plugin Dependencies
**Problem**: Complex plugin ecosystem, version conflicts
**Mitigation**: Pin all versions in requirements.txt, test thoroughly in Phase 1

### Issue 2: File Permission Issues
**Problem**: Volume mounts may have permission mismatches
**Mitigation**: Use appropriate user in containers, test with different host systems

### Issue 3: Build Time Performance
**Problem**: Large documentation site may take time to build
**Mitigation**: Use incremental builds in dev mode, optimise Dockerfile layers

### Issue 4: Monorepo Plugin Complexity
**Problem**: mkdocs-monorepo-plugin adds complexity
**Mitigation**: Test with simple structure first, then add complexity

### Issue 5: Hot Reload Issues
**Problem**: File watching may not work correctly in containers
**Mitigation**: Use polling mode if needed, test on different platforms

## Success Criteria for Entire Project

1. Docker Compose setup builds without errors
2. MkDocs site builds successfully from mounted source
3. Nginx serves the built site correctly
4. Development mode supports hot reload
5. Production mode performs one-shot build efficiently
6. All tests pass
7. Documentation is complete and clear
8. No security vulnerabilities introduced

## Non-Goals (Out of Scope)

- CI/CD integration (separate concern)
- HTTPS/SSL termination (can be added later)
- Multi-site support (focus on single site first)
- Database integration (static site only)
- Authentication/authorisation (static serving only)

## Next Steps

Once this plan is approved:
1. Create GitHub issue for tracking
2. Create feature branch
3. Implement Phase 1
4. Write tests for Phase 1
5. Review and iterate
6. Proceed to Phase 2, etc.
