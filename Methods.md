## Get token:

#### GET REQUEST

**URL**: `https://icyftl.ru/ezgen/api/generate`

**Result**: token with length=32.

########################################################################

## Generate report:

#### POST REQUEST

**URL**: `https://icyftl.ru/ezgen/api/generate`

**Important arguments**:  
> group_name - name of your group  
> student_snp - your `Surname Name Patronymic`  
> teacher_snp - teacher's `Surname Name Patronymic`  
> year - Report's year  
> prac_number - Task's number  
> code - Compressed code files in `base64`

**Attention**:  
You must compress your `.java` files into `.zip` file and encode it into `base64`.  
In the archive must be only files. Not directories with files.  

**See `example.py`**

**Optional arguments**:  
> target_content - Your target of the task  
> teor_content - Your theory of the task  
> conclusion_content - Your conclusion of the task  
> literature_used_content - Your literature of the task  


**Result**:
`.zip` archive with generated pages.

THIS LIST WILL BE UPDATED