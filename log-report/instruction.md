There's an Apache-style access log at /app/access.log. Each line looks like:

<client-ip> - - [<timestamp>] "<METHOD> <path> HTTP/<version>" <status> <bytes>

Parse the log and write a summary report as JSON to /app/report.json. The report
must satisfy all of the following:

1. It is a JSON object containing exactly the keys total_requests, unique_ips,
   and top_path (no other keys).
2. total_requests is an integer equal to the total number of request lines in
   the log.
3. unique_ips is an integer equal to the number of distinct client IP
   addresses that appear in the log.
4. top_path is a string: the request path (the token between the HTTP method
   and "HTTP/<version>") that appears most often across all lines.
