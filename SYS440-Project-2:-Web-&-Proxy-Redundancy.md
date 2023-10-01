`frontend ha`
    `bind *:80`
    `default_backend webpool`
`backend webpool`
    `balance roundrobin`
    `server web01 10.0.5.100:80 check`
    `server web02 10.0.5.101:80 ch`eck