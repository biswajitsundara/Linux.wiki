## Directory Commands

**1. Create a directory**
```console
mkdir <dir_name>
mkdir mydir
```

**2. List of all files and folders**
```console
ls
```

**3. Get the current directory**
```console
pwd
```

**4. Change the directory**
```console
cd <dir_name>
E.g cd mydir
```

**5. Remove the directory**
```console
rmdir <dir_name>
E.g rmdir mydir
```

## File Commands

**1. Create an empty file**
```console
touch <file_name>
touch helloworld.txt
```

**2. Create multiple empty files**
```console
touch <file_name> <file_name>
touch hello.txt hi.txt
```

**3. Create multiple empty files**
```console
touch <file_name> <file_name>
touch hello.txt hi.txt
```

**4. Create a file and add content**
```console
cat > myfile.txt
//type your file contents
//Press ENTER and then CONTROL+D to save the file
```

**5. Remove a file**
```console
rm <file_name>
E.g rm myfile.txt
```

**6. Copy file/directory**
* Using `cp` command we can copy files and directories
* Lets say there's an existing file `hi.txt` with contents
* And we have an empty file `hello.txt`
* And we want to copy the contents from `hi` to `hello`
```console
cp <existing_file> <new_file>
E.g cp hi.txt hello.txt
```