# API integration

### I Don't see any ads!
This can happen, sometimes the provider does something wrong, but most of the time (and when you are testing locally) your ads get blocked from showing.
That's right, ads don't show when testing locally. The easiest way to avoid this is by testing your game on a server (online).

Another work around would be to adjust your [/etc/hosts](https://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/).

# Website

### Why isn't my game active? It works and I uploaded it successfully.
This can happen when the plugin is not initialized.
Make sure to add `initApi` function to the game.

### When do I get paid?
Payment is sent through once data is collected at the end of each month.
Payments have a maximum payment term of 8 weeks.

# Known Issues

### I signed up as a publisher but am marked as a developer. Why does this happen?
We are currently investigating an issue with user roles.
Users who sign up as publishers do have the correct role.
These users are just shown with the incorrect label on the website.
We are working on resolving this.

### Why is my API tag is not marked as active?
This is a known issue which is being investigated.
