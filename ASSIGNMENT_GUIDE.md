# Cloud Native Visual Analytics - Assignment Guide

## What We're Building
We're going to set up a complete analytics system on Rahti (OpenShift) with ClickHouse as our database and Grafana for beautiful dashboards. You'll work with a real movie dataset and create interactive visualizations showing insights like top directors and movie trends.

---

## Part 1: Getting ClickHouse Running on Rahti

### Step 1.1: Create a Password Secret
First, you need to create a secret that stores your ClickHouse password. Think of this like storing a key in a vault that Rahti can access:

```bash
oc create secret generic clickhouse --from-literal=clickhouse-password=YOUR_SECURE_PASSWORD
```
Replace `YOUR_SECURE_PASSWORD` with something secure (e.g., `MySecurePass123!`).

### Step 1.2: Deploy ClickHouse
Now let's bring ClickHouse to life:

```bash
oc apply -f clickhouse-deployment.yaml
```

Check if it's running:
```bash
oc get pods
oc describe pod <clickhouse-pod-name>
oc logs <clickhouse-pod-name>
```

Wait until you see `Running` and `Ready 1/1` status.

### Step 1.3: Access the ClickHouse Web Interface
Get your public URL:

```bash
oc get route clickhouse
```

You'll see something like: `clickhouse-yournamespace.apps.rahti.csc.fi`. Visit that URL in your browser. You can log in with username `clickhouse` and the password you created earlier.

### Step 1.4: Create the Movies Table
Copy this SQL and run it in the ClickHouse Web UI:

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

This creates an empty table waiting for data.

### Step 1.5: Import the Movie Data
1. Download the CSV: https://people.arcada.fi/~welandfr/temp/kaggle_metacritic_movies.csv
2. Use a tool like DbGate to upload it, or use the ClickHouse CLI
3. Verify it worked:
```sql
SELECT COUNT(*) FROM movies;
SELECT * FROM movies LIMIT 5;
```

You should see thousands of movies in your table.


---

## Part 2: Set Up Grafana for Beautiful Dashboards

### Step 2.1: Deploy Grafana
Time to set up our visualization tool. Deploy it just like ClickHouse:

```bash
oc apply -f grafana-deployment.yaml
```

Get your Grafana URL:
```bash
oc get route grafana
```

Visit that URL and log in with `admin` and the password from your `grafana-admin-secret`.

### Step 2.2: Change Your Admin Password
Once you're logged in, it's a good idea to change the default password:
1. Click your profile icon in the top right
2. Click **Admin** → **Edit Profile**
3. Set a new password

### Step 2.3: Add ClickHouse as a Data Source
Now we need to tell Grafana how to talk to ClickHouse:

1. Go to **Connections** → **Data sources**
2. Click **Add data source**
3. Search for and select **ClickHouse**
4. Fill in these details:
   - **Host**: `clickhouse` (this is the internal Kubernetes name)
   - **Port**: `8123`
   - **Username**: `clickhouse`
   - **Password**: Your ClickHouse password
   - **Database**: `default`
5. Click **Save & test** and look for the green checkmark

If you see a green checkmark, you're all set! Grafana can now talk to your database.

---

## Part 3: Build Your Dashboard

Now for the fun part—creating interactive visualizations. You'll add four panels to show different insights about the movies. 

### Panel 1: Top Directors by Movie Count
This shows which directors have directed the most movies.

**SQL Query:**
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

**Visualization**: Bar chart

### Panel 2: Average Metascore by Genre
See which genres have the highest average ratings.

**SQL Query:**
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

**Visualization**: Bar chart

### Panel 3: Movie Count by Release Date
Track how many movies were released over time—spot trends and patterns.

**SQL Query:**
```sql
SELECT 
    releaseDate,
    COUNT(*) as movies_count
FROM movies
WHERE releaseDate != ''
GROUP BY releaseDate
ORDER BY releaseDate
```

**Visualization**: Time series or line chart

### Panel 4: Metascore Distribution
Understand how movie scores are distributed—how many are highly rated vs. poorly rated.

**SQL Query:**
```sql
SELECT 
    ROUND(metascore / 10) * 10 as score_range,
    COUNT(*) as count
FROM movies
WHERE metascore > 0
GROUP BY ROUND(metascore / 10) * 10
ORDER BY score_range
```

**Visualization**: Bar chart

### Creating the Dashboard
1. In Grafana, click **Dashboards** → **+ New Dashboard**
2. Click **Edit**
3. For each panel:
   - Click **+ Add Panel**
   - Paste the query in the SQL editor
   - Click **Run** to test it
   - Change the visualization type (bar chart, time series, etc.)
   - Click **Apply**
4. Once all four panels are added, click **Save** and name it "Movie Analytics"

---

## Troubleshooting

Got stuck? Here are the most common issues:

### Pod won't start
```bash
oc describe pod <pod-name>
oc logs <pod-name>
```
Check the error message and make sure your secret was created correctly.

### Can't connect Grafana to ClickHouse
- Make sure the ClickHouse pod shows `Running` with `oc get pods`
- Double-check the Host is `clickhouse` (not the full URL)
- Port should be `8123`
- Make sure password matches what you set in the secret

### CSV import fails
- Your CSV file might have columns that don't match the table schema
- Try importing with DbGate—it's easier than the CLI
- Make sure there are no extra special characters in your file

### Can't access the routes
```bash
oc get route
```
If it's not showing a URL, you may need to recreate the route with:
```bash
oc create route edge clickhouse --service=clickhouse --port=8123
```


## Resources
- Rahti Documentation: https://docs.csc.fi/
- ClickHouse Docs: https://clickhouse.com/docs/
- Grafana Docs: https://grafana.com/docs/
- GitHub: https://github.com/fw-teaching/rahti-openshift-yaml
