## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + (endless scroll)

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

+ `/dashboard`
  + `HungrIndex`
    + `Hungrs`
      + `Likes`
      + `Comments`

+ `/users/blog/:userId`
  + `ProfileComponent`
  + `userIdHungrs`

bonus
+ `/explore/trending`
