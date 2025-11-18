# TODO-A: Docker Compose Setup for MkDocs Site with Nginx

Derived from PLAN-A.md

## Phase 1: MkDocs Builder Container

### Setup
- [ ] Create `docker/mkdocs/` directory
- [ ] Create `docker/mkdocs/Dockerfile`
  - [ ] Use `python:3.12-slim` as base image
  - [ ] Install MkDocs and required plugins
  - [ ] Set working directory
  - [ ] Define build command as entrypoint
- [ ] Create `docker/mkdocs/requirements.txt`
  - [ ] Add mkdocs-material
  - [ ] Add mkdocs-macros-plugin
  - [ ] Add mkdocs-monorepo-plugin
  - [ ] Add mkdocs-minify-plugin
  - [ ] Add mkdocs-caption
  - [ ] Pin all versions

### Testing
- [ ] Build the mkdocs-builder image
- [ ] Test build with dyalog-docs mounted
- [ ] Verify site/ directory is created with correct structure
- [ ] Verify index.html exists in output
- [ ] Check for build errors or missing dependencies
- [ ] Clean up test outputs

### Success Criteria
- [ ] Image builds without errors
- [ ] MkDocs successfully builds the site from mounted source
- [ ] Output directory contains index.html and expected structure
- [ ] No errors about missing plugins or dependencies

## Phase 2: Nginx Web Server Container

### Setup
- [ ] Create `docker/nginx/` directory
- [ ] Create `docker/nginx/nginx.conf`
  - [ ] Configure for static file serving
  - [ ] Set appropriate cache headers
  - [ ] Configure index.html as default
  - [ ] Handle 404 errors gracefully
- [ ] Decide on Dockerfile approach (use official nginx:alpine or custom)

### Testing
- [ ] Create test HTML files
- [ ] Run nginx container with test config
- [ ] Verify nginx serves static files correctly
- [ ] Check cache headers are present (Cache-Control, ETag)
- [ ] Test 404 error handling
- [ ] Measure baseline performance
- [ ] Clean up test outputs

### Success Criteria
- [ ] Nginx serves static files correctly
- [ ] Cache headers present (Cache-Control, ETag)
- [ ] 404 errors handled appropriately
- [ ] Performance is acceptable (baseline measurement)

## Phase 3: Docker Compose Integration

### Setup
- [ ] Create `docker/docker-compose.yml`
  - [ ] Define mkdocs-builder service
  - [ ] Define nginx service
  - [ ] Define shared volume for site output
  - [ ] Set up networks (if needed)
  - [ ] Configure dependencies (nginx depends on builder)
- [ ] Create `docker/docker-compose.dev.yml`
  - [ ] Override for development mode
  - [ ] Enable watch mode for builder
  - [ ] Mount source as read-only
  - [ ] Configure port mapping for dev

### Testing
- [ ] Build all images with docker-compose build
- [ ] Start in production mode (one-shot build)
- [ ] Wait for build to complete
- [ ] Test nginx serves the built site
- [ ] Stop and clean up with docker-compose down
- [ ] Start in development mode
- [ ] Make a change to dyalog-docs source
- [ ] Verify rebuild triggered automatically
- [ ] Verify changes visible in browser
- [ ] Test docker-compose restart behaviour

### Success Criteria
- [ ] All containers start without errors
- [ ] Builder completes successfully
- [ ] Nginx serves the built site
- [ ] Volume sharing works correctly
- [ ] Development mode rebuilds on file changes
- [ ] Services restart correctly after docker-compose down/up

## Phase 4: Refinement and Optimisation

### Optimisation
- [ ] Optimise build times
  - [ ] Consider multi-stage Dockerfile if beneficial
  - [ ] Implement layer caching strategies
  - [ ] Minimise image sizes
- [ ] Add health checks
  - [ ] Builder: Check if site/ exists and is recent
  - [ ] Nginx: HTTP health check endpoint

### Documentation
- [ ] Create README.md in docker/ directory
- [ ] Add usage examples
- [ ] Add troubleshooting guide

### Security
- [ ] Run containers as non-root where possible
- [ ] Use read-only mounts where applicable
- [ ] Implement network isolation

### Convenience
- [ ] Add Makefile or script for common operations
  - [ ] `make build` - Build images
  - [ ] `make up` - Start production
  - [ ] `make dev` - Start development mode
  - [ ] `make down` - Stop and clean up
  - [ ] `make logs` - View logs

### Testing
- [ ] Test all convenience commands
- [ ] Verify build command works
- [ ] Verify up command works
- [ ] Verify dev command works
- [ ] Verify down command works
- [ ] Verify logs command works
- [ ] Test development workflow end-to-end
- [ ] Test health checks report correctly
- [ ] Verify containers run as non-root
- [ ] Measure and verify build times (< 30 seconds for rebuild)

### Success Criteria
- [ ] Build times are reasonable (< 30 seconds for rebuild)
- [ ] Health checks work and report correctly
- [ ] Documentation is clear and complete
- [ ] Security best practices followed
- [ ] Convenience commands work reliably
- [ ] Images are reasonably sized

## Final Validation

### Unit Testing
- [ ] Each container tested independently
- [ ] Core functionality verified
- [ ] Test cleanup confirmed

### Integration Testing
- [ ] Container orchestration tested
- [ ] Volume sharing verified
- [ ] Service dependencies tested
- [ ] Network connectivity verified

### End-to-End Testing
- [ ] Complete stack builds
- [ ] Site accessible via browser
- [ ] Full MkDocs site renders correctly
- [ ] Navigation works
- [ ] Search functionality works
- [ ] All MkDocs features functional
- [ ] Performance acceptable

### Development Workflow Testing
- [ ] Hot-reload functionality works
- [ ] File watching works correctly
- [ ] Error handling works (invalid markdown, etc.)
- [ ] Logs are accessible

## Project Completion Criteria

- [ ] Docker Compose setup builds without errors
- [ ] MkDocs site builds successfully from mounted source
- [ ] Nginx serves the built site correctly
- [ ] Development mode supports hot reload
- [ ] Production mode performs one-shot build efficiently
- [ ] All tests pass
- [ ] Documentation is complete and clear
- [ ] No security vulnerabilities introduced
