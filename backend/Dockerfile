FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install only production dependencies
RUN npm ci --omit=dev

# Copy backend source code
COPY . .

# Expose the backend port (update if your app uses a different one)
EXPOSE 5001

# Start the Node.js server
CMD ["npm", "start"]
