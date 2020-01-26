
***
**Difference between Append and Write Mode**<br>
Write (w) mode and Append (a) mode, while opening a file are almost the same. Both are used to write in a file. 
In both the modes, new file is created if it doesn't exists already.<br><br>

The only difference they have is, when you `open` a file in the `write` mode, the file is reset, resulting<br>
in deletion of any data already present in the file. While in `append` mode this will not happen.<br>
Append mode is used to append or add data to the existing data of file(if any). Hence, when you<br>
open a file in Append(a) mode, the cursor is positioned at the end of the present data in the file.<br>

***
### Reading and Writing in a Binary File<br>
A Binary file is similar to a text file, but it contains only large numerical data. The Opening modes are mentioned 
in the table for opening modes above.<br><br>

`fread()` and `fwrite()` functions are used to read and write is a `binary file`.<br><br>

fwrite(`data-element-to-be-written`, `size_of_elements`, `number_of_elements`,`pointer-to-file`);<br>
fread() is also used in the same way, with the same arguments like fwrite() function.<br>
Below mentioned is a simple example of writing into a binary file<br><br>

const char *mytext = "The quick brown fox jumps over the lazy dog";<br>
FILE *bfp= fopen("test.txt", "wb");<br>
if (bfp)<br>
{<br>
fwrite(mytext, sizeof(char), strlen(mytext), bfp);<br>
fclose(bfp);<br>
}<br>