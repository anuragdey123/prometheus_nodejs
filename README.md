# Prometheus Node.js Monitoring Example

This project demonstrates how to monitor a Node.js application using Prometheus. It includes a simple Express.js server that exposes metrics in Prometheus format.

## Project Structure

```
prometheus_nodejs_project/
├── node-metrics-app/     # Node.js application
│   ├── package.json      # Dependencies and scripts
│   └── server.js         # Express server with metrics endpoint
└── prometheus/          
    └── prometheus.yml    # Prometheus configuration
```

## Prerequisites

- Node.js (v14 or later)
- npm (comes with Node.js)
- Docker (for running Prometheus)

## Setup and Running

1. **Install Node.js dependencies**:
   ```bash
   cd node-metrics-app
   npm install
   ```

2. **Start the Node.js application**:
   ```bash
   npm start
   ```
   The application will be available at http://localhost:3000

3. **Run Prometheus using Docker**:
   ```bash
   docker run -d -p 9090:9090 -v /path/to/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
   ```
   Replace `/path/to/prometheus` with the actual path to your `prometheus` directory.

4. **Access Prometheus UI**:
   - Open http://localhost:9090 in your browser
   - Go to Status > Targets to see if the Node.js app is being scraped
   - Go to Graph and try querying `http_requests_total`

## Available Endpoints

- `GET /` - Simple hello message
- `GET /metrics` - Prometheus metrics endpoint

## Metrics Collected

- Default Node.js metrics (CPU, memory, etc.)
- Custom `http_requests_total` counter that increments on each request

## License

MIT
