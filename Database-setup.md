Start using postgres:
```
psql postgres
```
Create user:
```
CREATE USER store_user WITH PASSWORD '123';
```

Create dev and test databases:
```
CREATE DATABASE store;
CREATE DATABASE store_test;
```
Connect to dev database and grant all privileges:
```
\c store;
GRANT ALL PRIVILEGES ON DATABASE store TO store_user;
```
Connect to test database and grant all privileges:
```
\c store_test

GRANT ALL PRIVILEGES ON DATABASE store_test TO store_user;
```
Start migrations:
```
yarn dev-up
```