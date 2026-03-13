# Linux Command Line Practice Assignment

This repository contains basic Linux command exercises performed using Ubuntu on WSL. The tasks demonstrate file management, searching, compression, downloading files, permissions, and environment variables.

---

## 1. Creating and Renaming Files/Directories

Create a directory named `test_dir`.

```bash
mkdir test_dir
```

Navigate into the directory and create an empty file.

```bash
cd test_dir
touch example.txt
```

Rename the file using `mv`.

```bash
mv example.txt renamed_example.txt
```

Explanation:  
`mkdir` creates directories, `touch` creates empty files, and `mv` is used to rename or move files.

---

## 2. Viewing File Contents

Display the contents of `/etc/passwd`.

```bash
cat /etc/passwd
```

Display the first 5 lines.

```bash
head -5 /etc/passwd
```

Display the last 5 lines.

```bash
tail -5 /etc/passwd
```

Explanation:  
`cat` shows the entire file content.  
`head` displays the beginning of a file.  
`tail` displays the end of a file.

---

## 3. Searching for Patterns

Search for lines containing the word **root** in `/etc/passwd`.

```bash
grep "root" /etc/passwd
```

Explanation:  
`grep` is used to search for specific patterns within files.

---

## 4. Zipping and Unzipping

Compress the `test_dir` directory.

```bash
zip -r test_dir.zip test_dir
```

Extract the zip file into a new directory.

```bash
unzip test_dir.zip -d unzipped_dir
```

Explanation:  
`zip` compresses files and directories.  
`unzip` extracts compressed files.

---

## 5. Downloading Files

Download a file using `wget`.

```bash
wget https://example.com/sample.txt
```

Explanation:  
`wget` downloads files from the internet using a URL.

---

## 6. Changing Permissions

Create a file named `secure.txt`.

```bash
touch secure.txt
```

Change the file permissions to read-only for everyone.

```bash
chmod 444 secure.txt
```

Explanation:  
`chmod` modifies file permissions.  
Permission `444` means read-only access for owner, group, and others.

---

## 7. Working with Environment Variables

Set an environment variable named `MY_VAR`.

```bash
export MY_VAR="Hello, Linux!"
```

Check the variable value.

```bash
echo $MY_VAR
```

Explanation:  
`export` creates environment variables available in the current shell session.

---

## Tools Used

- Ubuntu (WSL)
- Linux Command Line
- Git
- GitHub

---

## Author

Ipshita Samal
