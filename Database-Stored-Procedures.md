The following stored procedures are accessible to server user execute privilege from the MySQL `retirement-simulation-study` database.

# User Authentication
## Session Authentication
### auth_login
### auth_logout
### auth_purge
## User Accounts
### user_create
### user_delete
### user_exists
### user_read
### user_update_email
### user_update_name
### user_update_password
# Surveys
## Participant Data Survey
### survey_pd_create
### survey_pd_read
### survey_pd_status
### survey_pd_update
## Retirement Survey
### survey_rt_create
### survey_rt_read
### survey_rt_status
### survey_rt_update
# Simulation
## Session Management
### sim_session_create
### sim_session_status
### sim_session_end
## State
### sim_session_read
### sim_session_update
## Market
### sim_market_read
# Administration
## Metadata
### metadata_user_count