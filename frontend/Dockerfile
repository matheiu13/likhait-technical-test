FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

RUN mkdir -p /deps && cp package*.json /deps/ && npm install --prefix /deps

# Install dependencies
RUN npm install

# Copy the rest of the application
COPY . .

# Expose port
EXPOSE 5173

# Start the development server
CMD ["npm", "run", "dev", "--", "--host"]