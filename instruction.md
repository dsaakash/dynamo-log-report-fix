There is an access log in the working directory at `/app/access.log`. Analyze the traffic and summarize what you find by creating a JSON file at `/app/report.json`.

Success Criteria:
1. Parse `/app/access.log`.
2. Output your summary to `/app/report.json` with the following keys:
   - `total_requests`: The total number of requests in the log.
   - `unique_ips`: The number of unique IP addresses.
   - `top_path`: The most frequently requested path.
