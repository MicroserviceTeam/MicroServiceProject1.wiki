Welcome to the MicroServiceProject1 wiki!

#URL:

##Students Server

1. add a new student:router.post('/api/students')

2. modify a student's information:router.put('/api/students/:sid')

3. add courses to students:			router.post('/api/students/:sid/courses/:cid')

4. delete students:				router.delete('/api/students/:sid')

5. delete courses from students:		router.delete('/api/students/:sid/courses/:cid')

6. get a student's information:			router.get('/api/students/:sid')

7. get all students:			        router.get('api/students')

8. change data model:				router.post('api/students/models')

9. delete data model:				router.delete('/api/students/models')

10. data partition:				router.put('/api/students/partitions')

11. server status and DB capacity:		router.get('/api/studens/status')

##Courses Server

1. add a new course:			        router.post('/api/courses')

2. modify courses' information:			router.put('/api/courses/:id')

3. add students to courses:			router.post('/api/courses/:cid/students/:sid')

4. delete courses:				router.delete('/api/courses/:cid')

5. delete students from courses:		router.delete('/api/courses/:cid/students/:sid')

6. get a course's information:			router.get('/api/courses/:cid')

7. get all courses:				router.get('/api/courses')

8. change data model:				router.post('/api/courses/models')

9. delete data model:			        router.delete('/api/courses/models')

10. data partition:				router.put('/api/courses/partitions')

11. server status and DB capacity:		router.get('/api/courses/status')

