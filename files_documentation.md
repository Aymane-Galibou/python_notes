# import csv (to import the module that handle excel file)

# to open a file 
    with open("file_path",mode="",encoding="") as my_file:

# to read the content of a file 
with open("file_path",mode="r",encoding="utf-8") as my_file:
    content=my_file.read()

# to read just a chunk of the file, for example 20 character
with open("file_path",mode="r",encoding="utf-8") as my_file:
    chunk=20
    content=my_file.read(20) 
    content2=my_file.read(20) # it is going to show the second 20 character
    
# to read chunk by chunk of the file till the end,

with open('file_path',mode='w') as my_file :
    chunk_size=100
    chunk_content=my_file.read(chunk_size) 
    while len(chunk_content) >0:
        my_file.write(chunk_content)
        chunk_content=my_file.read(chunk_size)

# to give the reader a new position of reading 
with open("file_path",mode="r",encoding="utf-8") as my_file:
    chunk=20
    content=my_file.read(20) 
    my_file.seek(pos_nb)
    content2=my_file.read(20) # it is going to show the  20 character starting from pos_nb

# to write something within the file
with open("file_path",mode="w",encoding="utf-8") as my_file
    my_file.write("the content that u need to put inside the file")

# csv Reader 
with open("file_path",mode="r",encoding="utf-8") as dic_file:
    content=csv.reader(dic_file,delimiter=',')

# csv writer 
with open("file_path",mode="r",encoding="utf-8") as dic_file:
    my_file_writer=csv.writer(dic_file,delimiter=',')
    my_file_writer.write(csv_row)

# csv DicReader (it show content as a list of dictionary such as the dictionary keys are the columns key)
with open('X:/mini_project/csv_py/lt_update.csv',mode='r',encoding='utf-8-sig') as csv_file:
    content=csv.DictReader(csv_file)
    print(content)
    

# csv DicWriter
with open("output1.csv","w",encoding="utf-8",newline='') as wt_file:
    fieldnames=[col1,col2,col3,col4....];
    wt_file_writer=csv.DictWriter(wt_file,fieldnames=fieldnames); //[those fieldnames shout be the same as in the content that u gonna write]
    wt_file_writer.writeheader() ;// [to write the fieldnames ]
    my_row={'col1':'value1','col2':'value2','col3':'value3'...}
    wt_file_writer.writerow(my_row)
    

# csv DicWriter if u read from file and you write in other and u want to write new fields not the same as in the file from u read
# the key is to verify that the dictionaries that u write has the same key as in the fieldnames 
mapping = {
    'adress': 'adresse',
    'nom _comp': 'nom_complete',
    'local': 'localisation'
}

with open("X:/mini_project/csv_py/test.csv", "r", encoding="utf-8-sig") as reading_file:
    reader = csv.DictReader(reading_file)
    new_fieldnames = [mapping.get(h, h) for h in reader.fieldnames];//[create new fields based on the mapping dictionary old:new]
    with open("output.csv", "w", encoding="utf-8", newline='') as writing_file:
        writer = csv.DictWriter(writing_file, fieldnames=new_fieldnames)
        writer.writeheader()
        for row in reader:
            new_row = {mapping.get(k, k): v for k, v in row.items()} // [you should write a row that has the new_fieldnames]
            writer.writerow(new_row)