{
  "id": "mod-foo-1.0.0",
  "name": "It's foo baby!",
  "provides": [
    {
      "id": "foo",
      "version": "1.0"
    }
  ],
  "requires": [],
  "permissionSets": [],
  "launchDescriptor": {
    "dockerImage": "mod-foo-1.0.0",
    "dockerPull": false,
    "dockerArgs": {
      "HostConfig": {
        "Memory": 268435456,
        "PortBindings": { "8081/tcp": [ { "HostPort": "%p" } ] }
      }
    },
    "env": [
      { "name": "JAVA_OPTIONS",
        "value": "-XX:MaxRAMPercentage=66.0"
      }
    ]
  }
}