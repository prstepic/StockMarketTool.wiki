# Server.js
### A User's stockList 
This is the data that will be sent to the front end when a user requests to see their dashboard
```
[{
ticker: string,
lastPrice: double
},
{
ticker: string,
lastPrice: double
}
]
```
### Data for a specific stock
This is the data that will be sent to the front end when the user requests to view a particular stock
```
{
  "c": double,
  "h": double,
  "l": double,
  "o": double,
  "pc": double,
  "t": int
}
```