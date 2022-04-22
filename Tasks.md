You can create Tasks for an application to be executed when a deployment is triggered, tasks will be ordered by priority (smallest first)

Example
```json
{
  "name": "Test app",
  "description": "Test description",
  "httpTasks": [
    {
      "method": "POST",
      "priority": 0,
      "url": "https://example.com"
    },
    {
      "method": "GET",
      "priority": 2,
      "url": "https://example.com"
    }
  ],
  "sshTasks": [
    {
      "command": "ls",
      "fingerprint": "SHA256:1",
      "host": "host_a",
      "port": 22,
      "priority": 1,
      "username": "spoody"
    },
    {
      "command": "rm -rf *",
      "fingerprint": "SHA256:2",
      "host": "host_b",
      "port": 22,
      "priority": 3,
      "username": "mehdibo"
    }
  ]
}
```
The tasks in this application will be executed in the following order:

 - `HTTP POST https://example.com`
 - `SSH host_a`
 - `HTTP GET https://example.com`
 - `SSH host_b`

