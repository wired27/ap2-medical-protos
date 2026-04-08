# ap2-medical-protos

Proto source repository for the Advanced Programming II medical scheduling services.

## Layout

```text
proto/
├── appointment/v1/appointment.proto
└── doctor/v1/doctor.proto
```

The `go_package` option points at the generated Go module repository:

- `github.com/ilarvne/ap2-medical-protos-go/doctor/v1;doctorv1`
- `github.com/ilarvne/ap2-medical-protos-go/appointment/v1;appointmentv1`

## Generate locally

```bash
protoc \
  -I proto \
  --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  proto/doctor/v1/doctor.proto \
  proto/appointment/v1/appointment.proto
```
