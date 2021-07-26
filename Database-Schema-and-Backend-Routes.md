<img src="https://github.com/cheshirekate8/stardewValleyOutfitPlanner/blob/c39e9a3838ab4f71cadf895e4f89adeb99590c3d/drawSQL-export-2021-07-26_17_48.png">

***

# Backend Routes

## Users
```GET /api/users/```
Returns the information for all users

```GET /api/users/:id```
Returns the information for one user

## Sessions
```GET /api/auth/```
Returns the information for the logged in user

```POST /api/auth/signup```
Signs a new user up

```POST /api/auth/login```
Logs in a user

```DELETE /api/auth/```
Logs out a user

## Outfits
```GET /api/outfits/```
Returns all outfits

```GET /api/user/:userId/outfits/```
Returns the information for a single user's outfit

```POST /api/user/:userId/outfits/```
Save a user's outfit for the first time

```PATCH /api/outfits/user/:userId/```
Edit a user's outfit

```DELETE /api/outfits/user/:userId/```
Deletes a user's outfit

## Comments
```GET /api/comments/```
Returns all comments

```GET /api/comments/:commentID```
Returns a single comment

```GET /api/comments/outfit/:outfitId/```
Returns the comments for a single user's outfit

```GET /api/comments/user/:userId```
Returns the all comments from a single user.

```PATCH /api/comments/:commentId/```
Edit a single comment

```DELETE /api/comments/:commentId/```
Deletes a single comment