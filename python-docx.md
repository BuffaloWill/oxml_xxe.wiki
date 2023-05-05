### Build the vulnerable code and start the container

The vulnerable docker container is in `./test/python-docx-vulnerable`:

```bash 
cd ./test/python-docx-vulnerable
docker build --tag pdocx .
docker run --rm -d -p 5000:5000 --name pdocx pdocx
```

### Build the exploit docx

The following example build creates a docx that outputs /etc/passwd:

![Screenshot from 2023-05-05 07-03-48](https://user-images.githubusercontent.com/1125757/236441717-5f0a83fe-c542-4e83-8c2f-615b21b40836.png)

### Use the test script to upload the file

The test directory has a simple script to upload your exploit file.

```
ruby test/upload_file_to_endpoint.rb output/output_1683284041_all_rr.docx
```

The contents from /etc/passwd inside the container should be displayed in the response.

![Screenshot from 2023-05-05 07-06-19](https://user-images.githubusercontent.com/1125757/236442116-f28fe632-668f-489e-9110-a35fd08263ac.png)

```
