# List of Common Bug Fixes:

Before reading through this, make sure your virtual environment is activated.
Then, ```pip install -r requirements.txt```

## Migrating Alembic Databases

1) Error with env.py when running "alembic revision --autogenerate"

```File "alembic/env.py", line 4, in <module>
   from config import Config
   ModuleNotFoundError: No module named 'config'
```

To fix, set PYTHONPATH environment variable to '/path/to/COVE/backend' and restart terminal.