# E-commerce Go

An experimental attempt at creating an e-commerce headless backend in Go.

## Directory Structure

```
├─── main.go
├─── core
|    ├─── orders
|    |   |─── order.go
|    |   |─── orders_api.go
|    |   |─── orders_gql.go
|    |   |─── orders_ws.go
|    |   |─── orders_pb.go
├─── plugins
|   |─── state_machine
|   │    ├─── state_machine.go
|   |─── strategy
|   │    ├─── strategy.go
|   |─── payment
|   |   │   ├─── my_fatoorah
|   |   │   ├─── tap
|   |   │   ├─── paymob
|   |   │   ├─── payment.go
|   |─── db
|   |─── pos
|   |─── sms
|   |─── whatsapp
|   |─── tracking
|   |─── graphql
|   |   ├─── types
|   |─── websocket
|   |─── protobuf
├─── test
|   ├─── factories
|   ├─── mocks
|   ├─── core
|   |    ├─── orders
|   |    |   |─── order_test.go
|   |    |   |─── orders_api_test.go
|   |    |   |─── orders_gql_test.go
|   |    |   |─── orders_ws_test.go
|   ├─── plugins
|   |   |─── state_machine
|   |   │    ├─── state_machine_test.go
```