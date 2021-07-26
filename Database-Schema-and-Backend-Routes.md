<img src="https://github.com/cheshirekate8/stardewValleyOutfitPlanner/blob/c39e9a3838ab4f71cadf895e4f89adeb99590c3d/drawSQL-export-2021-07-26_17_48.png">

***

# Backend Routes

## Users
```GET /api/users/```
Returns the information for all users

```GET /api/users/:id```
Returns the information for one user

```GET /api/users/:id/outfit```
Returns the information for a user's outfit

## Sessions
```GET /api/auth/```
Returns the information for the logged in user

```POST /api/auth/signup```
Signs a new user up

```POST /api/auth/login```
Logs in a user

```DELETE /api/auth/```
Logs out a user