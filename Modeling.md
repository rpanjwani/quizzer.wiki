Initial modeling of a quiz app:

Models:

    Schools(id, name, address, state, zip_code, active)
    Probably need to keep track of which schools are using it and whether to cut off 
    access based on payments, etc.

    Users (id, school_id, name, password, password_salt, start_date, end_date, active, role_id[FK])
    Some way of tracking users (and their role) and which school they belong to and the ability 
    for them to log in using password credentials. The user has no access if they're not active.

    Roles(id, title, desc)
    Student, teacher, principal, admin, etc.

    Privileges(id, title, desc, url)
    Privileges determines access. Url refers to a page or a route. Application logic can 
    determine who has access to which portion of the site. E.g. looking at a list of 
    teachers in a school who use the app, or looking at student scores, etc.

    Roles_Privileges(id, role_id[FK], privilege_id[FK])
    Privileges are strictly based on roles to make it easy to manage them.

    Quizzes(id, desc, max_score(calculated))
    max_score is automatically calculated based on question points (via triggers, etc.).

    Questions(id, quiz_id[FK], text, points)
    A quiz will contain a set of questions each of which has designated points.

    Answer_Choices(id, question_id[FK], text, correct)
    A question has answer choices, one of which is correct (boolean).

    Quizzes_Students(id, quiz_id[FK], student_id[FK], date_submitted, score)
    Keep track of which student took which quizzes and their score.

    Students_Answers(id, student_id[FK], answer_id[FK]): 
    (assuming a question only belongs to one quiz).
    Store student answers to questions on a quiz. Allows us to gauge student strengths 
    and weaknesses. Also allows us to determine which questions tend to be tough/easy. 
    This table is normalized, so it's not very convenient. 
    Probably a good idea to have a view which contains quiz and question for each record.

Further Questions:

- Can a user have multiple roles? Do roles have expiration?
- Can privileges be rolled up into a group?
- How many times can a student take a quiz?
- What is the signup process? Does a teacher enroll his/her students?
- Do we want to restrict teachers in a school to access only their students' records?
- Is there a quiz time limit? e.g. 30 minutes
- Can teachers customize quizzes: 
  - create their own questions/quizzes, 
  - create a custom quiz assembled from a question bank?
- Will a question be reused on different quizzes? The above model assumes that a question only belongs to one quiz. It's better to reuse a question, rather than copy it and to give it a new id for a different quiz in terms of metrics and analytics.
- Can teachers prompt students to take certain quizzes at certain times to accompany the course work?
- Can teachers restrict students from taking quizzes? Dictate as to when they can take a quiz?
- Should questions have certain tags which reflect a particular focus area to allow teachers to gauge student strong and weak areas? e.g. derivation, integration, angular momentum, etc.
- Some sort of answer correctness indicator: as in if the answer is false, is it close to being correct, or is it just way off? A way to gauge student's grasp of the concept.
