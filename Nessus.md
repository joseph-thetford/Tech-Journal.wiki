# Nessus
## Getting Started
1. Start Nessus: `sudo systemctl start nessusd`
2. Nvigate to: https://127.0.0.1:8834
3. Login with student/335Champ!

## Create New Scan
1. Go to Policies > NEW > Advanced Scan
2. Select Discovery
    * Uncheck "Test the local host"
3. Default Assessment options will work fine
4. Plugins: Only enable Local Security Check plugins if you can log in to the server.
5. Save the Policy
## Use the New Scan
1. Go to Scans to create a new scan, select User Defined Policy that you just made
2. Add host(s) as target(s)
3. Name the scan
4. Launch the scan
5. Wait
6. View results, can filter by severity