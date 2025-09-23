read and act on github repos, while not taking on too many permissions we need

User stories

Brian (ind dev) - with github repo under personal account
Paul (org owner) - multiple repos under org account (not ind account)
Tom (dev) - read / write access to individual repos (within the org)
Tries to add access FIRST, before org owner
Evan (dev) read / write access to individual repos (within the org AND personal account)
mempool (open source) - fork under ind or org
Paul (owner) - onboard to hive, creates hive login token, visits electa workspace, hive does not see installation_id for the PM app
Paul creates PM token for the stakwork org
Paul has to create a personal token for the PM app? (for the OWNER)
Tom (dev) - onboard to hive, creates hive login token, visits electa workspace, hive does not seem PM app token for Tom
Tom is redirected to github, to create that token (no action required - redirect)
Tom visits another stakwork (org) workspace, senza-lnd, hive is aware that Tom has PM app token, status = green, no action required

Requirements

Login to Hive website (with github)
User invited to a workspace
User create a workspace and attach a repo in an org they control
Individual == org so the same applies
User create a workspace and attach a repo in an org they dont control

Architecture

Tables
source_control_org
source_control_tokens

org / ind can give access by installing the Hive App at the org level ( all or select repos)
person oAuth token tied to github app
permissions set for the Hive Chat APP in general
Installing the app creates installation_id
Tom invited to workspace, loads dashboard (install id exists)
Tom has no oAuth token for repo
Tom goes to oAuth link through the github client_id (github app => Hive Chat PM)
redirects to github (either login or redirect BACK to Hive)
generate new token for Tom for the Org
Individual has sourceControl org record == same as company org

Tokens
Login token
PM app token
App token per org
User specific token per PM app