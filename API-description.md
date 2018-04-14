1. ### getControllers/:**$user_id**
return array of controllers by **$user_id**
```
{
    notifications: [{
	mac: [string],
	description: [strig]
	color: [green|yellow|red]
    }],
    controllers: [{
	mac: [string],
	description: [string],
	probability: [float],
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
}
```
2. ### getUserById/:**$user_id**
return user's login by **$user_id**
```
{
    login: [string]
}
```