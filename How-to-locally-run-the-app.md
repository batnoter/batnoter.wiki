```
make network
make postgres
make createdb
make migrateup
cp quicknoter.yaml .quicknoter.yaml
go run main.go serve
```