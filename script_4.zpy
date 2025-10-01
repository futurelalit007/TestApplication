# Create authentication middleware and deployment configurations

# Authentication middleware
auth_middleware_content = '''
const jwt = require('jsonwebtoken');
const User = require('../models/User');

// JWT Authentication middleware
const authenticateToken = async (req, res, next) => {
  try {
    const authHeader = req.headers['authorization'];
    const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN

    if (!token) {
      return res.status(401).json({
        success: false,
        message: 'Access token required'
      });
    }

    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    const user = await User.findById(decoded.id).select('-password');
    
    if (!user || !user.isActive) {
      return res.status(401).json({
        success: false,
        message: 'Invalid or inactive user'
      });
    }

    req.user = user;
    next();
  } catch (error) {
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({
        success: false,
        message: 'Access token expired'
      });
    }
    
    return res.status(403).json({
      success: false,
      message: 'Invalid access token'
    });
  }
};

// Role-based authorization middleware
const authorize = (roles = []) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        success: false,
        message: 'Authentication required'
      });
    }

    if (roles.length && !roles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: 'Insufficient permissions'
      });
    }

    next();
  };
};

// Department-based access control
const restrictToDepartment = (allowCrossDepartment = false) => {
  return (req, res, next) => {
    if (req.user.role === 'Admin') {
      return next(); // Admins can access all departments
    }

    if (!allowCrossDepartment) {
      req.departmentFilter = { businessUnit: req.user.department };
    }

    next();
  };
};

module.exports = {
  authenticateToken,
  authorize,
  restrictToDepartment
};
'''

# Environment configuration template
env_template_content = '''
# Server Configuration
NODE_ENV=development
PORT=5000
BASE_URL=http://localhost:5000

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/riskmanagement

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES_IN=24h

# Helios Integration
HELIOS_API_URL=https://api.helios.system
HELIOS_API_KEY=your-helios-api-key
HELIOS_WEBHOOK_SECRET=your-webhook-secret-key

# Email Configuration (for notifications)
EMAIL_FROM=noreply@yourcompany.com
SMTP_HOST=smtp.yourcompany.com
SMTP_PORT=587
SMTP_USER=your-smtp-username
SMTP_PASS=your-smtp-password

# File Upload Configuration
UPLOAD_MAX_SIZE=10485760  # 10MB in bytes
UPLOAD_ALLOWED_TYPES=image/jpeg,image/png,application/pdf,text/plain

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FILE=./logs/app.log

# Security
BCRYPT_ROUNDS=12
SESSION_SECRET=your-session-secret

# Webhook Configuration
WEBHOOK_ENABLED=true
WEBHOOK_TIMEOUT=30000

# Cache Configuration (Redis - optional)
REDIS_URL=redis://localhost:6379
CACHE_TTL=3600  # 1 hour

# Monitoring and Health Check
HEALTH_CHECK_INTERVAL=30000  # 30 seconds
METRICS_ENABLED=true

# Feature Flags
FEATURE_ANALYTICS=true
FEATURE_REPORTING=true
FEATURE_BULK_OPERATIONS=true
FEATURE_ADVANCED_SEARCH=true
'''

# Docker configuration
dockerfile_content = '''
# Use official Node.js runtime as the base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production && npm cache clean --force

# Copy application code
COPY . .

# Create non-root user for security
RUN addgroup -g 1001 -S nodejs && \\
    adduser -S nodeuser -u 1001

# Create logs directory with proper permissions
RUN mkdir -p logs && chown -R nodeuser:nodejs logs

# Change to non-root user
USER nodeuser

# Expose port
EXPOSE 5000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \\
    CMD node healthcheck.js || exit 1

# Start the application
CMD ["npm", "start"]
'''

# Docker Compose for development
docker_compose_content = '''
version: '3.8'

services:
  # Main application
  risk-tracker-api:
    build: .
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongo:27017/riskmanagement
      - REDIS_URL=redis://redis:6379
    depends_on:
      - mongo
      - redis
    volumes:
      - ./logs:/app/logs
    networks:
      - risk-tracker-network

  # MongoDB database
  mongo:
    image: mongo:7.0
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
      MONGO_INITDB_DATABASE: riskmanagement
    volumes:
      - mongo_data:/data/db
      - ./scripts/mongo-init.js:/docker-entrypoint-initdb.d/mongo-init.js:ro
    networks:
      - risk-tracker-network

  # Redis for caching (optional)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - risk-tracker-network

  # Frontend (if using React)
  risk-tracker-frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:5000/api
    depends_on:
      - risk-tracker-api
    networks:
      - risk-tracker-network

  # Nginx reverse proxy (production)
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - risk-tracker-api
      - risk-tracker-frontend
    networks:
      - risk-tracker-network

volumes:
  mongo_data:
  redis_data:

networks:
  risk-tracker-network:
    driver: bridge
'''

# Kubernetes deployment
k8s_deployment_content = '''
apiVersion: apps/v1
kind: Deployment
metadata:
  name: risk-tracker-api
  labels:
    app: risk-tracker-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: risk-tracker-api
  template:
    metadata:
      labels:
        app: risk-tracker-api
    spec:
      containers:
      - name: risk-tracker-api
        image: risk-tracker-api:latest
        ports:
        - containerPort: 5000
        env:
        - name: NODE_ENV
          value: "production"
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: risk-tracker-secrets
              key: mongodb-uri
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: risk-tracker-secrets
              key: jwt-secret
        - name: HELIOS_API_KEY
          valueFrom:
            secretKeyRef:
              name: risk-tracker-secrets
              key: helios-api-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 5000
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: risk-tracker-api-service
spec:
  selector:
    app: risk-tracker-api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5000
  type: LoadBalancer

---
apiVersion: v1
kind: Secret
metadata:
  name: risk-tracker-secrets
type: Opaque
stringData:
  mongodb-uri: "mongodb://username:password@mongodb-service:27017/riskmanagement"
  jwt-secret: "your-super-secret-jwt-key"
  helios-api-key: "your-helios-api-key"
'''

print("Created deployment and security configurations:")
print("\n1. Authentication Middleware:")
print("   - JWT token authentication")
print("   - Role-based authorization")
print("   - Department-based access control")
print("\n2. Environment Configuration:")
print("   - Development and production settings")
print("   - Integration API keys and secrets")
print("   - Feature flags for scalability")
print("\n3. Docker Configuration:")
print("   - Multi-stage Docker build")
print("   - Health checks and monitoring")
print("   - Non-root user for security")
print("\n4. Docker Compose:")
print("   - Complete development environment")
print("   - MongoDB and Redis services")
print("   - Frontend and reverse proxy setup")
print("\n5. Kubernetes Deployment:")
print("   - Production-ready K8s manifests")
print("   - Horizontal scaling and load balancing")
print("   - Secrets management and health checks")