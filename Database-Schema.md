![drawSQL-export-2022-06-23_13_29](https://user-images.githubusercontent.com/96891670/175393971-6a00d85e-7d13-4169-982a-879efd07edbe.png)

## `users`
column name| data type| details
----------- | ----------- | ----------- 
id| integer| not null, primary key
userName| string| not null, unique
email| string| not null, unique
hashedPassword| binary| not null
createdAt| datetime| not null
updatedAt| datetime| not null
