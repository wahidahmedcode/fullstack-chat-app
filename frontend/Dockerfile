# --------- Stage 1: Build ---------
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package configuration
COPY package*.json ./

# Install all dependencies (including devDependencies)
RUN npm ci

# Copy the rest of the frontend source code
COPY . .

# Build the frontend application (Vite)
RUN npm run build

# --------- Stage 2: Serve ---------
FROM nginx:alpine

# Copy the built assets from the builder stage
# Vite outputs to /dist directory
COPY --from=builder /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
