The project is currently in pre-alpha, and the database will change frequently.

##standards##
Stores 'Standards', a.k.a Grades or Classes, available in the database. Each standard shall have a list of subjects offered by the app.

##standard##
Stores the courses and other resources offered under the 'Standard'. Eg: should have a database link of all subjects and it's respective available courses. 

##course##
Contains database of lessons, course wide quizzes, and blog topics, and other resourceetc.. (eg: subject, standard, board, etc...)

##quiz##
Contains database of all the quizzes that BodhiProcessor can offer. Each quiz must contain data that related it to a standard, course and lesson, so that quiz can be dynamically picked depending on what the user (eg: student or teacher) would like to take a quiz on (eg: quiz for 12th standard student for the subject of mathematics, lesson probability).