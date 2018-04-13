1. ### getControllers/:**$user_id**
1. return array of controllers by **$user_id**
1. ```
1. [{
1.     mac: [string],
1.     desctipiton: [string],
1.     probability: [int],
1.     color: [green|yellow|red],
1.     ports: [{
1.         value: [int],
1.         type: [string],
1.         description: [string],
1.         min_value: [int],
1.         max_value: [int],
1.         measurement: [string]
1.     }]
1. }]
1. ```