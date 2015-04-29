# Using Go.

You'll need [Go](https://golang.org/) installed. So, [please do it](https://golang.org/dl/).

# Dependencies

Inside ```server``` folder, run:

```

$ go get

```

# Starting the server

Inside the ```server``` folder, run:

```

$ go build
$ server

```

# Testing

Inside ```server``` folder, run:

```

$ go test ./... -cover -bench .

```