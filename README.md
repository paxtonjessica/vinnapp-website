# dinnrapp.com

The website for `dinnrapp.com`. Plain files, hosted for free on GitHub Pages.

- `.well-known/apple-app-site-association`: tells iPhones that `dinnrapp.com/j/...` links belong to the Dinnr app (Team `PAJT6FX6BM`, bundle `com.vinnapp.app`). Must be at exactly `https://dinnrapp.com/.well-known/apple-app-site-association`, over HTTPS, with no redirect.
- `404.html`: GitHub Pages shows this for any page that doesn't exist, including invite links like `/j/K7QM`. If Dinnr isn't installed, the phone opens the link in Safari, lands here, and goes straight to the App Store.
- `index.html`: the home page.
- `CNAME`: the domain. `.nojekyll`: makes GitHub Pages publish the `.well-known` folder.

- `privacy.html` (dinnrapp.com/privacy) and `support.html` (dinnrapp.com/support): the Privacy Policy and Support pages. App Store Connect links to both. `style.css` is their shared look.

If the app starts collecting something new (or stops), update `privacy.html` and the App Privacy answers in App Store Connect to match.

iPhones download the Apple file when Dinnr is installed or updated, so changes to it reach people after the next install or update.
