Welcome to the disgo wiki!

# Disgo Proposal

[Disgo Heroku](http://disgo.herokuapp.com/#/)

- [MVP List](https://github.com/stevielum1/disgo/wiki/MVP-List)
- [Schema](https://github.com/stevielum1/disgo/wiki/Schema)
- [Frontend Routes](https://github.com/stevielum1/disgo/wiki/Frontend-Routes)
- [Backend Routes](https://github.com/stevielum1/disgo/wiki/Backend-Routes)
- [Sample State](https://github.com/stevielum1/disgo/wiki/Sample-State)

Change Log:
- Add `salt` column to `Users` table (8/7/18)
- Change `name` column in `Servers` table to be indexed and unique (8/8/18)
- Add membershipErrors to sample state (8/10/18)
- Remove `DELETE /api/memberships/:id` from backend routes. Used `dependent :destroy` (8/10/18)