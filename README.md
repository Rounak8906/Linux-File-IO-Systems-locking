# Linux-File-IO-Systems-locking
Ex07-Linux File-IO Systems-locking
# AIM:
To Write a C program that illustrates files copying and locking

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux IO Systems locking

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## 1.To Write a C program that illustrates files copying 
```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "Usage: %s SOURCE DESTINATION\n", argv[0]);
        return EXIT_FAILURE;
    }

    char block[1024];
    int in = open(argv[1], O_RDONLY);
    if (in == -1) {
        perror("Error opening source file");
        return EXIT_FAILURE;
    }

    int out = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC,
                   S_IRUSR | S_IWUSR);
    if (out == -1) {
        perror("Error opening destination file");
        close(in);
        return EXIT_FAILURE;
    }

    ssize_t nread;
    while ((nread = read(in, block, sizeof(block))) > 0) {
        if (write(out, block, nread) != nread) {
            perror("Error writing to destination file");
            close(in);
            close(out);
            return EXIT_FAILURE;
        }
    }

    if (nread == -1) {
        perror("Error reading source file");
        close(in);
        close(out);
        return EXIT_FAILURE;
    }

    close(in);
    close(out);
    return EXIT_SUCCESS;
}
```






## 2.To Write a C program that illustrates files locking

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/file.h>
#include <unistd.h>

static void display_lslocks(void) {
    printf("\nCurrent lslocks output:\n");
    fflush(stdout);
    (void)system("lslocks");
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <filename>\n", argv[0]);
        return EXIT_FAILURE;
    }

    const char *file = argv[1];

    printf("Opening %s\n", file);

    /* The file must already exist and be readable and writable. */
    int fd = open(file, O_RDWR);
    if (fd == -1) {
        perror("Error opening file");
        return EXIT_FAILURE;
    }

    /* Acquire a shared lock. */
    if (flock(fd, LOCK_SH) == -1) {
        perror("Error acquiring shared lock");
        close(fd);
        return EXIT_FAILURE;
    }

    printf("Acquired shared lock using flock\n");
    display_lslocks();

    sleep(1);

    /* Try to upgrade to an exclusive lock without waiting. */
    if (flock(fd, LOCK_EX | LOCK_NB) == -1) {
        perror("Error upgrading to exclusive lock");
        (void)flock(fd, LOCK_UN);
        close(fd);
        return EXIT_FAILURE;
    }

    printf("Acquired exclusive lock using flock\n");
    display_lslocks();

    sleep(1);

    /* Release the lock. */
    if (flock(fd, LOCK_UN) == -1) {
        perror("Error unlocking");
        close(fd);
        return EXIT_FAILURE;
    }

    printf("Unlocked\n");
    display_lslocks();

    if (close(fd) == -1) {
        perror("Error closing file");
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```


## OUTPUT
files copy

<img width="767" height="148" alt="image" src="https://github.com/user-attachments/assets/7645a8a2-f661-41ec-a531-28ba623af1ab" />

files lock


<img width="1060" height="566" alt="image" src="https://github.com/user-attachments/assets/84c0e56b-ef69-4485-ada1-43d03067c42b" />



# RESULT:
The programs are executed successfully.
