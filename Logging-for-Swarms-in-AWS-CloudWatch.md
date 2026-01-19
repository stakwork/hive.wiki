# CloudWatch Logging Architecture

All logs are sent by Docker using the CloudWatch driver

## Log Group Structure

```
/swarms/superadmin/

/swarms/{swarm-id}/
│   ├── stakgraph.sphinx
│   ├── jarvis.sphinx
│   ├── boltwall.sphinx
│   ├── redis.sphinx
│   ├── navfiber.sphinx
│   ├── repo2graph.sphinx
│   └── neo4j.sphinx
```
