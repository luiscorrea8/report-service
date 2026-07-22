# report-service

curl http://localhost:8087/api/reports

curl http://localhost:8087/api/reports/1

curl -X POST http://localhost:8087/api/reports \
-H "Content-Type: application/json" \
-d '{"productId":"ACC001","reportType":"GENERAL","startDate":"2026-01-01","endDate":"2026-01-31"}'

curl -X DELETE http://localhost:8087/api/reports/1

http://localhost:8086/swagger-ui/index.html#/debit-card-controller/findAll