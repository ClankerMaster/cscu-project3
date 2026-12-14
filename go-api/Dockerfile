FROM golang:1.22-alpine AS builder
WORKDIR /src

COPY go.mod ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -o /go-api .

FROM alpine:3.22
WORKDIR /app

COPY --from=builder /go-api .

EXPOSE 9090

ENTRYPOINT ["./go-api"]
