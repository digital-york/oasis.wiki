
## For OASIS Admin

### To add new terms

### To delete terms

### To update terms

## For Technical people

There are some rake tasks in app/lib/tasks/authorities.rake. As long as received the required CSV file, run individual rake tasks to do the CRUD. 

As the generated/updated authority files should be merged back to master, a new branch should be created before running any rake tasks.

First run:

```bash
git checkout -b authority_update_20180803 (change to any sensible branch name you like)
```

When finished updating, create a PR and get it merged to master.

### To create a brand new (non existing) authority file

Run:

```bash
RAILS_ENV=production bundle exec rake authorities:create_yaml[CSV_FILE_NAME] > config/authorities/XXXX.yml
```


### To add new terms

Run:
```bash

```

### To delete terms

### To update terms