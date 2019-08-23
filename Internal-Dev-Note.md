# Database setup

1 Application expects postgreSQL database: `fe_interview_db`

2 To parse question content from .md to JS objects

```
cd server
node test_md_to_json.js
```

Result:

3 To create necessary schema

`./bin/configure_db.sh`

4 To seed database

`node seed_db.js`

