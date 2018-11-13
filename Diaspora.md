Currentrly Diaspora does not support LDAP so we cannot allow device user to connect and be admin.

You have create a user yourself and make it an admin for now.

To make youself an admin you need to run diaspora console:

````
. /var/snap/diaspora/common/config/diaspora.env
cd /snap/diaspora/current/diaspora/
bundle exec rails console
````

Then run one of these commands with your username:

````
Role.add_admin User.where(username: "the_username").first.person           # Add an user as admin by username
Role.add_admin User.where(email: "the_email").first.person                 # Add an user as admin by email
Role.add_moderator User.where(username: "the_username").first.person       # Add an user as moderator by username
Role.add_moderator User.where(email: "the_email").first.person             # Add an user as moderator by email
Role.add_spotlight User.where(username: "the_username").first.person       # Add an user to the 'community spotlight' by username
Role.add_spotlight User.where(email: "the_email").first.person             # Add an user to the 'community spotlight' by email
Role.add_spotlight Person.where(diaspora_handle: "username@pod.tld").first # Add an user to the 'community spotlight' by diaspora handle (other pod), make sure that at least one user of your pod follows that account
````