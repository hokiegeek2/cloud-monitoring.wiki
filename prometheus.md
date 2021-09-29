# Prometheus Queries

Example of an "and" query for one metric
```
arkouda_reported_timestamp{job='arkouda', arkouda_server_name='hokiegeek2'}[1m]
```

Math on results

```
arkouda_number_of_requests_per_command{command='connect'} * 2
arkouda_response_times_per_command{command='binopvs'}  / ignoring(command) arkouda_reported_timestamp
```

Aggregation Queries

```
sum(arkouda_number_of_requests_per_command)
avg(arkouda_response_times_per_command{command='create'})
avg(arkouda_response_times_per_command{command='create'})*100
```

Joins Across 2..n Metrics

```
{__name__=~"arkouda_response_times_per_command|arkouda_reported_timestamp"}
{__name__=~"arkouda_response_times_per_command|arkouda_reported_timestamp",arkouda_server_name="hokiegeek2"}
{__name__=~"arkouda_response_times_per_command|arkouda_reported_timestamp",arkouda_server_name="hokiegeek2",command='create'}
```

Potpourri

```
arkouda_response_times_per_command{command='binopvs'}  on (arkouda_server_name) arkouda_reported_timestamp 
arkouda_response_times_per_command{command='binopvs'}  and ignoring(command) arkouda_reported_timestamp 
arkouda_response_times_per_command{command='binopvs'}  and ignoring(command) arkouda_reported_timestamp
arkouda_response_times_per_command{command='binopvs'} / arkouda_reported_timestamp

arkouda_reported_timestamp{job='arkouda', arkouda_server_name='hokiegeek2'}[1m] / on (arkouda_server_name) arkouda_number_of_requests_per_command

arkouda_number_of_requests_per_command{command='connect'} / on (arkouda_server_name) arkouda_reported_timestamp
```