SQL database design changes


![stompySQLDesign](https://user-images.githubusercontent.com/85223524/208057497-739d339b-e93a-4252-91a6-65b459ede556.JPG)


Requirements:
- user types [user, dev, admin]
- register new users
- login with email and password
- change password
- remove own user
- admin users can view list of users and elevate a user to dev or admin
- admin and dev users can create / remove a project
- view list of projects and new, open, assigned or resolved bugs
- view list of bugs assigned to a project
- view details of a bug and all comments
- dev able to change priority and assign bug to a dev or multiple devs
- dev able to resolve bug
- users, devs and admins are able to make comments on a bug
- reporting user / dev is able to assign initial priority
- notifications to dev / user linked to a bug when new comment is made or bug is resolved