**Experiment 1 – Linux Commands and File System Navigation**  
**Aim**  
To study and execute basic Linux commands for file-system navigation, file creation, copying, moving, renaming, viewing, and deleting files and directories.  
**1. Navigation commands**  
```  
pwd  
 ls  
 ls -l  
 ls -a  
 cd ..  
 cd ~  
   
```  
**2. Create directories and files**  
```  
mkdir -p ~/os_practicals/session_1  
 cd ~/os_practicals/session_1  
 mkdir LinuxLab  
 cd LinuxLab  
 touch file1.txt file2.txt file3.txt  
 ls  
   
```  
**3. Add and view file content**  
```  
cat > file1.txt  
   
```  
Type the following lines, then press `Ctrl+D` to save:  
```  
Welcome to Linux  
 Operating Systems Lab  
 Learning Linux Commands  
 File System Navigation  
   
```  
View the file:  
```  
cat file1.txt  
 head -n 3 file1.txt  
 tail -n 3 file1.txt  
 more file1.txt  
 more -3 file1.txt  
   
```  
Press `q` to exit `more`.  
**4. Copy, move, and rename**  
```  
cp file1.txt copy_file1.txt  
 mv copy_file1.txt renamed_file.txt  
 mkdir Backup  
 mv renamed_file.txt Backup/  
 ls  
 ls Backup  
   
```  
**5. Remove practice files and directories**  
```  
rm file2.txt  
 rm Backup/renamed_file.txt  
 rmdir Backup  
   
```  
Be careful: `rm` permanently removes files in normal Ubuntu usage. Check the filename before running it.  
**6. Manual pages**  
```  
man ls  
 man mkdir  
 man cp  
 man mv  
 man rm  
   
```  
Press `q` to exit each manual page.  
```  
   
```  
   
