# Oxomium upgrade 

A recommended sequence of steps to deploy updates safely in production.

## Best Practices

* **Backup the database** before running migrations
* **Run health checks** after deployment (monitor logs, ping health endpoints)
* **Automate** these steps in CI/CD pipelines using Oxomium GitHub realese or tag.

## 1. Update Code

```bash
# Update your codebase (fast-forward only to avoid merge commits)
git pull --ff-only
````


## 2. Update Dependencies

```bash
# Use the correct virtual environment
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```


## 3. Run Checks

```bash
# General system checks
python manage.py check

# Preview migrations (optional but useful)
python manage.py migrate --plan
```

## 4. Apply Migrations

```bash
python manage.py migrate --noinput
```

## 5. Collect Static Files

```bash
python manage.py collectstatic --noinput
# Or, to clear old files first:
python manage.py collectstatic --clear --noinput
```

---

## 6. Deployment Checks

```bash
python manage.py check --deploy
```
