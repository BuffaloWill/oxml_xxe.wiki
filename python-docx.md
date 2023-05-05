### Build the vulnerable code and start the container

The vulnerable docker container is in `./test/python-docx-vulnerable`:

```bash 
cd ./test/python-docx-vulnerable
docker build --tag pdocx .
docker run --rm -d -p 5000:5000 --name pdocx pdocx
```

### Build the exploit docx

The following example build creates a docx that outputs /etc/passwd:

