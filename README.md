# AI Model Monitoring Stack

A Docker-based monitoring solution for AI/ML models using InfluxDB, Telegraf, and Grafana.

## Overview

This project provides real-time monitoring of machine learning model performance metrics including:
- **Latency** - Model prediction time
- **Memory Usage** - RAM consumption during inference
- **Batch Size** - Number of samples processed
- **Error Rate** - Failed predictions
- **Accuracy** - Model prediction accuracy (when ground truth available)

## Architecture

- **InfluxDB** - Time-series database for storing metrics
- **Telegraf** - Collects system and application metrics
- **Grafana** - Visualization and dashboards
- **Python Monitor** - Wraps model predictions to capture metrics

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Python 3.8+
- pip

### Installation

1. Clone the repository:
```bash
git clone <repo-url>
cd ai-monitoring
```

2. Create environment file:
```bash
cp .env.example .env
# Edit .env with your InfluxDB credentials
```

3. Install Python dependencies:
```bash
pip install -r requirements.txt
```

### Running the Stack

1. Start containers:
```powershell
docker-compose up -d
```

2. Initialize InfluxDB (first time only):
```powershell
docker exec influxdb influx setup --bucket ai_metrics --org orgs --username admin --password password
```

3. Create InfluxDB token and add to `.env`

4. Run your monitoring:
```powershell
python monitor.py
```

### Access Dashboards

- **Grafana**: http://localhost:3000 (admin/admin)
- **InfluxDB UI**: http://localhost:8086

## Usage

Wrap your model predictions with the monitor:

```python
from monitor import predict, predict_proba

# For regular models
predictions = predict(model, input_data, ground_truth=y_true)

# For probabilistic models
probabilities = predict_proba(model, input_data, ground_truth=y_true, threshold=0.5)
```

## Configuration

### Python Environment

Configure via `.env` file:

```
INFLUXDB_URL=http://localhost:8086
INFLUXDB_TOKEN=your_token_here
INFLUXDB_ORG=your_organization_name_here
INFLUXDB_BUCKET=your_bucket_name_here
MODEL_NAME=my_model_v1
```

### Telegraf Configuration

Generate the default Telegraf configuration:

```powershell
docker run --rm telegraf telegraf config > telegraf.conf
```

Then update `telegraf.conf` with your InfluxDB credentials:

```ini
[agent]
    interval = "10s"
    flush_interval = "10s"

# Output: send data to InfluxDB
[[outputs.influxdb_v2]]
    urls = ["http://influxdb:8086"]
    token = "your_token_here"
    organization = "your_organization_name_here"
    bucket = "your_bucket_name_here"

# Input: listen for metrics over HTTP
[[inputs.http_listener_v2]]
    service_address = ":8080"
    paths = ["/metrics"]
    data_format = "influx"
```

The organization and bucket should match your `.env` file values.

## Project Structure

```
ai-monitoring/
├── monitor.py          # Python monitoring wrapper
├── telegraf.conf       # Telegraf configuration
├── docker-compose.yml  # Container orchestration
├── .env                # Environment variables (git ignored)
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Metrics Schema

All metrics are stored with the measurement name `ai_model_metrics` and include:

**Tags:**
- `model` - Model name identifier

**Fields:**
- `latency_ms` - Prediction latency in milliseconds
- `batch_size` - Number of samples processed
- `memory_mb` - Memory usage in MB
- `error_rate` - 0.0 (success) or 1.0 (error)
- `accuracy` - Model accuracy (optional)

## Troubleshooting

### Port already in use
If port 3000 is occupied, change Grafana port in docker-compose.yml:
```yaml
ports:
  - "3001:3000"
```

### InfluxDB connection refused
Ensure InfluxDB container is running:
```powershell
docker ps
```

### Metrics not appearing
Check that the model is being called with the monitor wrapper and `.env` credentials are correct.

## License

MIT
