# Prometheus Queries

Example of an "and" query for one metric
```
arkouda_reported_timestamp{job='arkouda', arkouda_server_name='hokiegeek2'}[1m]
```

Math on results

```
arkouda_number_of_requests_per_command{command='connect'} * 2
```

Reduction Queries

Sum of Metrics
```
sum(arkouda_number_of_requests_per_command)
avg(arkouda_response_times_per_command{command='create'})
```

```
arkouda_reported_timestamp{job='arkouda', arkouda_server_name='hokiegeek2'}[1m] / on (arkouda_server_name) arkouda_number_of_requests_per_command

arkouda_number_of_requests_per_command{command='connect'} / on (arkouda_server_name) arkouda_reported_timestamp
```