# Peer review
**Infosüsteem perelepitusteenuse parendamiseks ja statistilise info kogumiseks**

## Code review
### Front-end
At first glance, everything seems nice and tidy. However, there can still be some minor issues found.   

For example, some of the `service.ts` files are not located in `app/shared/services` folder when it would seem logical that they were there. In `login.component.ts`, LoginService is imported from `app/shared/services` and from there it is routed back to `app/login` folder where the actual `login.service.ts` is located. It seems that `login.service.ts` file would be better off where all the other `service.ts` files are. Same goes for `juhtumid.service.ts` file.   

There’s also an issue when “burger” menu appears for smaller screen sizes, the username and sign out button disappears.

### Back-end

* No design issues, antipatters or inefficient code found, but one minor detail is that `ut.tvp.backend.controller.UserController` password recovery and activation email contain hardcoded ip address. E.g. `http://193.40.11.125/kinnita/%s/%s`
* Bugs:
  * 

## Installation test
As for the installation ease of use, everything was fairly easy to follow, but it doesn’t mean that there weren’t any issues involved.    

There was a case, where _npm install_ and _npm start_ failed because there was already a newer version of _node_ and _npm_ installed and some additional steps were needed to downgrade the existing versions.    

One more minor notice, line `sudo -u backend createdb tvp_db` should be inserted before `sudo -u backend psql tvp_db -c "ALTER USER backend WITH PASSWORD 'backend';"`. Also, how would one run the project locally on a Windows operating system.

## Acceptance test

