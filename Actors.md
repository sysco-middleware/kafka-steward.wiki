Current Actors architecture:

```
( Collector)
|
+->(EventConsumer)
|
+->(EventProducer)
|
+->(EventRepository)
|
+->(TopicManager)
|
+->(ClusterManager)
  |
  +->(NodeManager)
```

## Workflow

1. `Collector` creates child actors
2. `ClusterManager` creates `NodeManager`
3. `TopicManager` and `ClusterManager` initialize querying `EventRepository`
4. Manager actors publish and consume events via `EventConsumer` and `EventProducer` to recreate local state. 
