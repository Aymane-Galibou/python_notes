## DATA TYPES

## #################################### [STRING] (suppose that we have a variabe called message)

# controll the case type
    message.lower()
    message.upper()
    message.capitalize()


# to count how many times a specific substring appears in a string
    message.count("sub_string")


# to find a substring in a string
    message.find("sub_string") ; returns the index of the first character of the first occurrence of the specified substring if it exists.If the substring is not found, it returns -1.


# to concat string
    '{} {}'.format(str1,str2) ; old

    f'{str1} {str2}' ; latest


# to replace substr1 by other substr2
    message.replace(substr1,substr2)


## #################################### [INT] (suppose that we have a variable called num) #################################### 

# arithmetic Operation

#    [addition] : nb1 + nb2
#    [Subtraction] :  nb1 - nb2
#    [Multiplication] :   nb1 * nb2
#    [Division] :  nb1/nb2
#    [Floor_division] :  nb1 // nb2 ; it return just the integer part of division
#    [Exponent] (power) : nb1 ** nb2
#    [Modulus]:    nb1 % nb2
#    [absolute_value] : abs(num)
#    [rapprochement] : round(num,nb?) ;rounds to nearest integer , if  The second argument nb exist so it tells Python how many digits to keep after the decimal point.


# to transform a number from string type into integer type (suppose we have a number has a string form & called [num_1])
    int(num_1);


## #################################### [LISTS] (suppose that we have a variable called my_list) #################################### 
# syntaxe 
    my_list=[ ]

# list loop 

# 1 to loop over the list 
        for element in my_list:
            print(element)

# 2 to loop over the list and access the index 

        for index,element in enumerate(my_list)
            print(index,element)

# 3 to the list  into string 
# sp is the string that separate each element from the other can be a " " | character ....
        string=sp.join(my_list) 
        print(string)


# 4 to the string into list 
# sp is the string that separate each element from the other can be a " " | character ....
        my_list=string.split(sp) 
        print(my_list)

## #################################### [tuple] (suppose that we have a variable called my_tuple) #################################### 
# syntaxe 
    my_tuple=( )
# the same things as lists just tuples are not mutable so we can not modify it's elements after creation 

## #################################### [sets] (suppose that we have a variable called my_set) #################################### 

# syntaxe 
    my_set={ }
# the sets does not support duplicated value 
# sets are mutable they can support updating after creation , also sets are unordered that's mean it's can change index in each time we run programe

# to compare a set with other set 

    set1 = {0, 1, 3, 4}
    set2 = {4, 5, 6, 7}
    print(A & B) or print(set1.intersection(set2)) # Union → {1, 2, 3, 4, 5}
    print(A | B) or print(set1.union(set2)) # Intersection → {3}
    print(A - B) or print(set1.difference(set2)) # Difference → {0,1,3}
    print(A ^ B)  # Symmetric Difference → {1, 2, 4, 5}

## #################################### [dictonary] (suppose that we have a variable called my_dict) #################################### 

# syntaxe 
    my_dict={'key1':'value1', ....}

# how to access to element
     my_dict['key'] | my_dict.get('key') |

# how to access to all keys 
    my_dict.keys()

# Returns all (key, value) pairs
    my_dict.items()         

# how to access to all keys 
    my_dict.values()

# how to update element 
    my_dict.update({'key1':'newvalue1',...}) | my_dict['key']='new value'

# how to delete element 
    del my_dict['key'] | my_dict.pop('key')





