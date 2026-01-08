# Use official Node.js image - slim version for smaller size
FROM node:22-alpine AS build

# Create app directory inside container
WORKDIR /app

# Copy only package.json first (better for caching)
COPY package*.json ./

# Install dependencies with cache optimization
RUN npm ci --only=production && npm cache clean --force

# Production stage
FROM node:22-alpine

WORKDIR /app

# Copy dependencies from build stage
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package*.json ./

# Copy rest of the project files
COPY . .

# Expose the port (change if your app uses another one)
EXPOSE 3000

# Start Node server
CMD ["node", "server.js"]
