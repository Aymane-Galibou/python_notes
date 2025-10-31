# documentation about operating system method and functions
# import os : 'to import the os module'



# ------------------- op method ------------------

# dir is used to print all the attributes defined inside an object or module or class
    print(dir(os))

#  to get the current directory
    print(os.getcwd())

#  list all files and folder which are in the current directory
    print(os.listdir()) 

# to change the directory navigation to new directory 
    os.chdir("path")

# to create one folder (in case u wrote the folder inside a folder not exist it not going to work)
     os.mkdir('path') ,

# to create multipl folders (it accept also folder inside other)
    os.makedirs('path')

# it removes the last on in the path (i.e it remove just one folder)
    os.rmdir('path')

# it removes the entire directory (more than one folder in the same time)
    os.removedirs("path") 

# print details about a specific file
    os.stat() 

# to get the value of an environment variable
    os.environ.get('variable_name')

#  it navigates in a Folder  through folder by folder  :
    os.walk('folder_path')
# exemple of use : 

for dirpath,dirnames,filenames in os.walk('folder_path') :
    print(dirpath)
    print(dirnames)
    print(filenames)




# ------------------- path method ------------------




# to concat two path  to configure a correct path (usually the path2 is a file_name)
    os.path.join('path1','path2')

# return the name of last directory or last file in the path
    os.path.basename('path')

# it split a path into a list based on '/' as a separator between micro_path
    os.path.split('path')  

# it returns true or false
    os.path.exists('path') 

# it returns true or false
    os.path.isdir('dir_path') #

# it returns true or false
    os.path.isfile('file_path') #

#  it separates the name and the file extension
    os.path.splitext('file_path') 