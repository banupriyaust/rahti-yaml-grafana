# Cloud Native Visual Analytics - Assignment Guide

## Overview
Deploy ClickHouse + Grafana on CSC Rahti (OpenShift) with movie dataset and create interactive dashboards.

---

## Part 1: Deploy ClickHouse to CSC Rahti

### Step 1.1: Prepare Secret (BEFORE deployment)
```bash
# Create the OpenShift Secret with your ClickHouse password
oc create secret generic clickhouse --from-literal=clickhouse-password=YOUR_SECURE_PASSWORD
```

### Step 1.2: Deploy ClickHouse
```bash
# Apply the deployment YAML
oc apply -f clickhouse-deployment.yaml

# Verify the pod is running
oc get pods
oc describe pod <clickhouse-pod-name>
oc logs <clickhouse-pod-name>
```

### Step 1.3: Access ClickHouse Web UI
```bash
# Get the Route URL
oc get route clickhouse
# Output will show: clickhouse-<namespace>.apps.rahti.csc.fi
```
Visit the URL in browser → ClickHouse Web UI loads at port 8123

**Note**: Username is `clickhouse`, password is what you set in the Secret.

### Step 1.4: Create Table for Movie Dataset
In the ClickHouse Web UI, execute this SQL:

```sql
CREATE TABLE movies (
    id UInt32,
    title String,
    releaseDate String,
    rating String,
    genres String,
    description String,
    duration String,
    tagline String,
    metascore Float32,
    metascore_count UInt32,
    metascore_sentiment String,
    userscore Float32,
    userscore_count UInt32,
    userscore_sentiment String,
    production_companies String,
    director String,
    writer String,
    top_cast String
) ENGINE = MergeTree()
ORDER BY (title);
```

### Step 1.5: Import CSV Dataset
1. Download the CSV: https://people.arcada.fi/~welandfr/temp/kaggle_metacritic_movies.csv
2. Use DbGate or ClickHouse CLI to import
3. Verify import:
```sql
SELECT COUNT(*) FROM movies;
SELECT * FROM movies LIMIT 5;
```

---

## Part 2: Deploy Grafana

### Step 2.1: Deploy Grafana
```bash
oc apply -f grafana-deployment.yaml
oc get route grafana
# Visit the URL and log in with admin/YOUR_INITIAL_PASSWORD
```

### Step 2.2: Change Admin Password
1. Log in to Grafana
2. Click profile icon (top right) → **Admin** → **Edit Profile**
3. Change password

### Step 2.3: Install ClickHouse Plugin
In Grafana:
1. Go to **Administration** → **Plugins**
2. Search for "ClickHouse"
3. Install the official ClickHouse datasource plugin

### Step 2.4: Add ClickHouse as Data Source
1. Go to **Connections** → **Data sources**
2. Click **Add data source**
3. Select **ClickHouse**
4. Configure:
   - **Host**: `clickhouse` (internal Kubernetes DNS)
   - **Port**: `8123`
   - **Username**: `clickhouse`
   - **Password**: Your ClickHouse password
   - **Database**: `default`
5. Click **Save & test**

---

## Part 3: Create Dashboard

### Panel 1: Top Directors by Movie Count
**Query:**
```sql
SELECT 
    director,
    COUNT(*) as movie_count,
    ROUND(AVG(metascore), 2) as avg_metascore
FROM movies
WHERE director != '' AND metascore > 0
GROUP BY director
ORDER BY movie_count DESC
LIMIT 15
```

**Panel Type**: Bar chart

### Panel 2: Average Metascore by Genre
**Query:**
```sql
SELECT 
    genres,
    ROUND(AVG(metascore), 2) as avg_metascore,
    COUNT(*) as movie_count
FROM movies
WHERE genres != '' AND metascore > 0
GROUP BY genres
ORDER BY avg_metascore DESC
LIMIT 20
```

**Panel Type**: Bar chart

### Panel 3: Movie Count by Release Date
**Query:**
```sql
SELECT 
    releaseDate,
    COUNT(*) as movies_count
FROM movies
WHERE releaseDate != ''
GROUP BY releaseDate
ORDER BY releaseDate
```

**Panel Type**: Time series or Line chart

### Panel 4: Metascore Distribution
**Query:**
```sql
SELECT 
    ROUND(metascore / 10) * 10 as score_range,
    COUNT(*) as count
FROM movies
WHERE metascore > 0
GROUP BY ROUND(metascore / 10) * 10
ORDER BY score_range
```

**Panel Type**: Bar chart

### Create Dashboard
1. In Grafana: **Dashboards** → **+ New Dashboard**
2. Click **Edit**
3. Add panels for each query above
4. Arrange and configure visualizations
5. Save dashboard as "Movie Analytics"

---

## Part 4: Optional - Second Dataset (Full Score)

### Ideas for Datasets:
- **E-commerce**: Sales transactions, customer behavior
- **Flights**: Flight delays, route popularity
- **Sports**: Team statistics, player performance
- **Finance**: Stock prices, crypto data
- **Weather**: Temperature trends, precipitation

### Process:
1. Find dataset on Kaggle with 1000-50000 rows
2. Download as CSV
3. Create new table in ClickHouse
4. Import data
5. Create second dashboard with:
   - Time-based aggregations (monthly trends, etc.)
   - Group-by dimensions (categories, regions, etc.)
   - Derived metrics (averages, percentiles, growth rates)

---

## Part 5: Report & Submission

### Report Structure:
1. **Introduction** - What you built and why
2. **Steps Taken**
   - ClickHouse setup and table creation
   - Data import process
   - Grafana deployment and configuration
   - Dashboard creation
3. **Screenshots**
   - OpenShift pod status: `oc get pods`
   - ClickHouse data verification
   - Grafana Data Source configuration
   - Final dashboard(s) with all panels
4. **Queries Used** (code formatted)
   - All SQL queries in proper code blocks
5. **Reflections**
   - What was easy?
   - What was difficult?
   - What did you learn?
   - Any challenges with Rahti/OpenShift?

### Export Dashboard as PDF:
1. In Grafana dashboard: **Share** → **Export**
2. Choose **PDF** option
3. Include in submission

### Submission Checklist:
- [ ] Report in PDF format
- [ ] Screenshots of running pods
- [ ] Screenshots of ClickHouse data
- [ ] Screenshots of Grafana dashboards
- [ ] All queries with explanations
- [ ] Personal reflections
- [ ] Optional: Second dataset dashboard

---

## Troubleshooting

### Pod won't start
```bash
oc describe pod <pod-name>
oc logs <pod-name>
```

### Can't connect Grafana to ClickHouse
- Check if ClickHouse pod is `Running`
- Verify Host/Port settings: use `clickhouse` and `8123`
- Check credentials match what you set

### CSV Import fails
- Ensure CSV format matches table schema
- Check column names and order
- Use DbGate for easier import

### Routes not accessible
```bash
oc get route
# Verify Status is "True"
# Try recreating with edge termination: oc create route edge <name> --service=<service> --port=<port>
```

---

## Quick Reference

**ClickHouse Access:**
- CLI: `oc exec -it <pod-name> -- clickhouse-client --user clickhouse --password <PASSWORD> --query "SELECT ..."`
- Web UI: `https://clickhouse-<namespace>.apps.rahti.csc.fi`

**Grafana Access:**
- Web UI: `https://grafana-<namespace>.apps.rahti.csc.fi`
- Default user: `admin`

**Useful Commands:**
```bash
# Create secret
oc create secret generic clickhouse --from-literal=clickhouse-password=PASSWORD

# Deploy
oc apply -f clickhouse-deployment.yaml
oc apply -f grafana-deployment.yaml

# Check status
oc get pods
oc get svc
oc get route

# Port forward for local access
oc port-forward <pod-name> 8123:8123

# View logs
oc logs <pod-name>

# Execute commands in pod
oc exec -it <pod-name> -- clickhouse-client ...
```

---

## Resources
- Rahti Documentation: https://docs.csc.fi/
- ClickHouse Docs: https://clickhouse.com/docs/
- Grafana Docs: https://grafana.com/docs/
- GitHub: https://github.com/fw-teaching/rahti-openshift-yaml
