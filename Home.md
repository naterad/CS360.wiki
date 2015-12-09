Welcome to the our CS360 final project wiki!

Description: Our website is a project information tool for disaster restoration companies. My brother owns a restoration company and really wants this tool. It is not so much a project management tool as it is a way for all parties to be on the same page. He, as the project manager, has to communicate between the home owner, insurance agent, claim adjuster, and anyone else that needs to be involved. This communication takes up a lot of his time and our tool will help with this. He will be able to create a project, update any information needed, and send it to everyone involved.  Those involved will have access to the information and the ability to ask questions and see responses.

The things we implemented include login, register new user, list projects page depending on user, create new project, view specific project, add comment to project, and view comments depending on project. 

few relevant screenshots
![one](https://github.com/naterad/CS360/images/one.png)
![one](https://github.com/one.png)
![four](https://github.com/four.png)
write a short paragraph describing each one.

Database Schema: Our database is fairly simple. We have three main collections: users, projects, comments. 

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
* user (associated with _users_ _id)
* user2 (associated with _users_ email)
* user3 (associated with _users_ email)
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


Future Work: Describe a roadmap for future development, with additional features you could add or changes to the interface.

Addition features:
* Upload documents to a project to share
* Calendar with deadlines, events