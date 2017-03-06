# Database

## Commands

### Create database
`php bin/console doctrine:database:create`

### Update Schema
`php bin/console doctrine:schema:update --force`

### Validate schema
`php bin/console doctrine:schema:validate`

### Validation errors oplossen
```
php bin/console doctrine:database:drop --force
php bin/console doctrine:database:create
php bin/console doctrine:schema:update --force
```

## Schema

![DBase Schema](http://i.imgur.com/zhlSDB9.png)