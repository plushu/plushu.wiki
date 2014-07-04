## Bash aliases

```bash
alias plushu="ssh -t plushu@example.com"

plushu example:echo "Hello World!"
```

## SSH Config host

```bash
cat >>~/.ssh/config <<EOF
Host plushu
  HostName example.com
  User plushu
  RequestTTY yes
EOF

ssh plushu example:echo "Hello World!"
```

## pluchu

See https://github.com/pluchu/pluchu