1. ### getControllers/:**$user_id**
return array of controllers by **$user_id**
```
[{
    mac: [string],
    description: [string],
    probability: [int],
    color: [green|yellow|red],
    ports: [{
        value: [int],
        type: [string],
        description: [string],
        min_value: [int],
        max_value: [int],
        measurement: [string],
        alert: [true|false]
    }]
}]
```