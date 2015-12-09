**Welcome to the our CS360 final project wiki!**

**Description:** Our website is a project information tool for disaster restoration companies. My brother owns a restoration company and really wants this tool. It is not so much a project management tool as it is a way for all parties to be on the same page. He, as the project manager, has to communicate between the home owner, insurance agent, claim adjuster, and anyone else that needs to be involved. This communication takes up a lot of his time and our tool will help with this. He will be able to create a project, update any information needed, and send it to everyone involved.  Those involved will have access to the information and the ability to ask questions and see responses.

We have talked with him multiple times about what he would like in the app and shown him various iterations to get his feedback. For the sake of the class, we scaled down some of the usability but the main functionality is there. 

The things we implemented include login, register new user, list projects page depending on user, create new project, view specific project, add comments to project, and view comments depending on project. 


![two](https://github.com/naterad/CS360/blob/master/images/two.png)
This is the login page. A user can either log in or click the Sign Up button to sign up.

![four](https://github.com/naterad/CS360/blob/master/images/four.png)
This is the project list page. All projects associated with the user will show up whether they got created by the user or added by someone else.

![one](https://github.com/naterad/CS360/blob/master/images/one.png)
This is the project info page. When you click on a project in the project list, this page shows up with all the other information about the project. You can add comments down at the bottom for everyone associated with the project to see and respond to. 
![three](https://github.com/naterad/CS360/blob/master/images/three.png)
This is the create project page. You add all the information for the project and click submit. All the fields are required except for the additional users at the bottom. You can add additional users too so they can view the project upon login. 



**Database Schema:** Our database is fairly simple. We have three main collections: users, projects, comments. 

The _users_ collection has the following attributes:
* _id (unique)
* email (primary key)
* first_name
* last_name
* password_hash

{
  "users":{
    "_id": ObjectId,
    "email":String,
    "first_name":String,
    "last_name":String,
    "password_hash":String
  }
}

The _projects_ collection has the following attributes:
* _id (unique, primary key)
* user (associated with _users_ _id): who created the project, project manager
* user2 (associated with _users_ email): user who can also view the project
* user3 (associated with _users_ email): user who can also view the project
* proj_num
* address
* carrier
* job_type
* start_date
* end_date
* claim

{
  "projects":{
    "_id": ObjectId,
    "user":ObjectId,
    "user2":String,
    "user3":String,
    "owner_name":String,
    "proj_num":String,
    "address":String,
    "carrier":String,
    "job_type":String,
    "start_date":String,
    "end_date":String,
    "claim":String
  }
}

The _comments_ collection has the following attributes:
* _id (unique)
* proj_id (associated with _projects_ _id)
* author
* date
* comment

{
  "comments":{
    "_id": ObjectId,
    "author":String,
    "date":String,
    "comment":String
  }
}



**Future Work:** 
* Status of project. Being able to mark as done or not. 
* Ability to edit a project once it is made. 
* Constraints of some of the project details.
* Different user rights. Admin can edit project but non-admin can't.
* Upload documents to a project to share.
* Calendar with deadlines, events.
* Ability to send texts/emails directly from app.
* Profile page. Ability to edit email preferences, etc.
* Ability to add infinite additional users to project.
* Change the name to something better but Jack grew on us. 