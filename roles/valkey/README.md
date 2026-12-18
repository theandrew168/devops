# valkey
Ansible role for installing [Valkey](https://valkey.io/)

## Configuration
| Variable | Default | Description |
| -------- | ------- | ----------- |
| `valkey_maxmemory` | `100mb` | Upper bound on memory usage |
| `valkey_maxmemory_policy` | `allkeys-lru` | How keys are evicted at max memory |