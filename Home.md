Welcome to the proj wiki!

## Test Script

```bash
#!/usr/bin/env bash


DIR=test-$(date +%s)

echo "Creating project $DIR"

mkdir $DIR
cd $DIR

DEBUG="create*" create 
```