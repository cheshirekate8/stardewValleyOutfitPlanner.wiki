<img src="https://github.com/cheshirekate8/stardewValleyOutfitPlanner/blob/bc3e3da4dbcf0f677299bc7fbc254b743eecc03f/wikiDocAssets/drawSQL-export-2021-07-26_17_48.png">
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

```PATCH /api/user/:userId/outfits/```
Edit a user's outfit

```DELETE /api/user/:userId/outfits/```
Deletes a user's outfit

## Comments
```GET /api/comments/```
Returns all comments

```GET /api/comments/:commentId```
Returns a single comment

```GET /api/comments/outfit/:outfitId/```
Returns the comments for a single user's outfit

```GET /api/comments/user/:userId```
Returns the all comments from a single user.

```PATCH /api/comments/:commentId/```
Edit a single comment

```DELETE /api/comments/:commentId/```
Deletes a single comment