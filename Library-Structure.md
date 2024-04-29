```mermaid
flowchart BT
    subgraph core
    direction TB
    nionutils(nionutils) -->nionui(nionui)
    nionutils --> niondata(niondata)
    nionui --> nionswift(nionswift)
    nionutils --> nionswift
    niondata --> nionswift
    end
    subgraph plugins
    direction BT
    alignment
    usim --> instrumentation-kit
    camera --> usim
    scan --> usim
    subgraph instrumentation-kit
    end
    subgraph devices
    dectris --> instrumentation
    camera-manager --> instrumentation
    superscan --> instrumentation
    end
    instrumentation --> instrumentation-kit
    video --> instrumentation-kit
    eels-analysis
    experimental
    end
    plugins --> core
```