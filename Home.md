This is an online course system that allows faculties and students to add, edit, delete and rate courses.  
***
### Roles 
* Admin: _An admin has access to manage all the users._
* Faculty: _A faculty can view, add, edit, delete his/her courses._  
* Student: _A student can view, add, delete, rate his/her courses._  
* Anonymous: _An anonymous can view the homepage and the signature courses of school._ 

    | Role        | Username      | password|
    | ----------- |:-------------:| -------:|
    | Admin       | test_admin    | 1       |
    | Faculty     | test_faculty  | 1       |
    | Student     | test_student  | 1       |
***
### Use case
* Anonymous: 
```
- view course list(rating sort - signature courses)
- view school info(location using google map)
```
* Admin: 
```
- register and login
- view signature courses(rating sort)
- edit faculty, student and self info
```
* Faculty: 
```
- register and login
- course: 
 > view signature courses(rating sort)
 > add, edit and delete a course
 > add and edit course website(eg. CS5001 course website)
```
* Student: 
```
- register and login(login with fb)
- course: 
 > view signature courses(rating sort) 
 > register, rate and drop a course
 > view course website
```
***
Group Members:  
Wen Zhang(github@wen-ivy-zhang)  
Zhe Feng(github@sunnyfz309)  
