# 1. getHardwareInfo/:$user_id
_Description:_ returns all known information about user's controllers and associated ports
```
{
    controllers: [{
        mac: [string],
        description: [string],
        probability: [float],
        ports: [{
            id_port: [int],
            type: [int],
            measurement: [string],
            description: [string],
            min_value: [int],
            max_value: [int]
        }]
    }]
}
```

# 2. getLogs/:$mac/:$port_id/:$n
_Description_: returns n is a number of points participating in plotting
```
{
    logs: [{
        time: [int],
        value: [int],
        status: [int]
    }]
}
```