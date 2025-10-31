# ------------------------------- Syntax 

# Conditions 
    if cdt :
        // instructions
    elif cdt : 
        // instructions 
    else : 
        // instructions


# for loop 
    for i in range( num ) :
        // instructions 

    for value in list 
        print(i) # you print values 

    for idx,value in enumerate(list) 
        print(idx,value) # you print index and value 


# functions 


# the syntax of function
    def functionName(params?):
        // instructions 

# define the default value of params if not passed as argument
    def functionName(params = 'defaultvalue'):
        // instructions 

# function that organize arguments to tuples and sets 
    def functionName(*args,**kwargs):
        print(args)
        print(kwargs)

    functionName('a','b',name='ahmed',age=15)  
    
    so params with * will collecte all single value and put them in a tupel
    params with ** will collect values and their key and put in a set


# ######################################### comprehension concepts #########################################

# -------------------------- for [list] -------------------------------

#       to fill a list from another list 

nums=[0,1,2,3,4,5,6,7,8,9]

#       the default method but it is not resumed 

            my_list=[]
            for i in nums :
                my_list.append(i)

#       this the comprehension method
            my_list=[n for n in nums]

#       if we need square of each element of the  other list 
            my_list=[n^2 for n in nums]


#       to take just the pair numbers 
            my_list=[n for n in nums if n%2 == 0]




# ------------------ for [dictionnary] -----------------------

#       to fill a dictionnary based on two lists one contains the key & the other contains the value

#       the default methode is this below:

            dic={}
            for name,hero in zip(a,b):
                dic[name]=hero
            print(dic)

#       the comprehension method :
            z=dict( zip( a , b ) )


# ------------------ for [tuple_in_list] -----------------------

#       to fill a list with pairs of tuples : [(a,1),(a,2),... ]

#       the default methode is this below:
            my_str="abcd"
            nums=[1,2,3,4]

            my_list=[]
            for i in my_str:
                for j in nums:
                    my_list.append((i,j))
            print(my_list)

#       the comprehension method :
            my_list=[(i,j) for i in my_str for j in nums]


# ################ map and lambda ##########3
#       map is a function that applies a function to an iterable  variable (list set ,dictionnary)

#       some uses example 

#       lambda is a function that take each item of iterable variable   #       and return what we applied to it as operation

        new_nums=map(lambda x :x^2 , nums) 
        new_nums=map(lambda x :(x+3)^2 , nums)



