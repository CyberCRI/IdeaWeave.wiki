# Ideaweaves Rest API entry points

## Auth
* /auth/signup **POST** `{email :your email, password :your password}`
* /auth/login **POST** `{email :your email, password :your password}`
* /auth/github **POST**
* /auth/twitter **POST**
* /auth/google **POST**
* /auth/personna **POST**

## Profile
* /me **GET**  _authrequired_
* /profile/:id **GET**
* /profile/:id **PUT** _authrequired_
* /profile/poster/:id **GET**
* /profile/activity/:id **GET**
* /profile/follow **POST** `{follower :id follower user,following : id following user}` _authrequired_
* /profile/unfollow **POST** `{follower :id follower user,following : id following user}` _authrequired_
* /profile/password **POST** _authrequired_

## Challenges

* /challenges **GET**
* /challenges **POST** -authrequired- take a challenge object
* /challenges/:id **PUT** -authrequired-
* /challenges/:id **DELETE** -authrequired-
* /challenge/template/:id **GET** -authrequired-
* /challenge/template/:id **POST** -authrequired-
* /challenges/tag/:tag **GET**
* /challenges/follow **POST** -authrequired-
* /challenges/follow **POST** -authrequired-

### Chat (around a particular challenge)

* /chat **GET**
* /chat **POST** -authrequired-
* /chat **put** -authrequired-
* /chat **DELETE** -authrequired-

## Projects

* /projects' **GET**
* /projects' **POST** -authrequired-
* /projects/:id **PUT** -authrequired-
* /projects/:id **DELETE** -authrequired-
* /project/follow **POST** -authrequired-
* /project/unfollow **POST** -authrequired-
* /projects/challenge/:challenge **GET**
* /projects/tag/:tag **GET**
* /project/urls/:id **GET**
* /project/files/:id **GET**
* /project/team/apply **POST** -authrequired-
* /project/team/apply **GET** -authrequired-
* /project/apply/:id **PUT** -authrequired-
* /project/add/:id **PUT** -authrequired-
* /project/ban/:id **PUT** -authrequired-
    




