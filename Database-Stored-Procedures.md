The following stored procedures are accessible to server user execute privilege from the MySQL `retirement-simulation-study` database.

# User Authentication
## Session Authentication
### auth_login
```sql
CALL auth_login(
    <{IN user_email varchar(255)}>,
    <{IN user_password char(60)}>
);
```
Given a valid user email and BCrypt password hash combination, returns a client ID and corresponding authentication code for token use.
### auth_logout
```sql
CALL auth_logout(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>
);
```
Given a valid client ID and corresponding authentication code, revokes the authentication validity of that combination.
### auth_purge
```sql
CALL auth_purge(
    <{IN user_email varchar(255)}>,
    <{IN user_password char(60)}>
);
```
Given a valid user email and BCrypt password hash combination, revokes all client ID/authentication code combinations.

## User Accounts
### user_create
```sql
CALL user_create(
    <{IN user_email varchar(255)}>,
    <{IN user_password char(60)}>,
    <{IN user_title varchar(20)}>,
    <{IN user_fname varchar(60)}>,
    <{IN user_initial varchar(1)}>,
    <{IN user_lname varchar(60)}>
);
```
Creates a new user. Does nothing if the user email is already registered.
### user_delete
```sql
CALL user_delete(
    <{IN user_email varchar(255)}>,
    <{IN user_password varchar(60)}>
);
```
Given a valid user email and BCrypt password hash combination, deletes a user's data completely in a manner compliant with GDPR deletion recommendations.
### user_exists
```sql
CALL user_exists(<{IN user_email varchar(255)}>);
```
Given an email, returns whether or not that email address is registered.
### user_read
```sql
CALL user_read(
    <{IN user_email varchar(255)}>,
    <{IN user_password varchar(60)}>
);
```
Given a valid user email and BCrypt password hash combination, returns user basic information (email, name fields).
### user_update_email
```sql
CALL user_update_email(
    <{IN user_email varchar(255)}>,
    <{IN user_password varchar(60)}>,
    <{IN user_new_email varchar(60)}>
);
```
Given a valid user email and BCrypt password hash combination, as well as a new email address that is not already registered to another account, changes the user's email to the new email address.
### user_update_name
```sql
CALL user_update_name(
    <{IN user_email varchar(255)}>,
    <{IN user_password varchar(60)}>,
    <{IN user_title varchar(20)}>,
    <{IN user_fname varchar(60)}>,
    <{IN user_initial varchar(1)}>,
    <{IN user_lname varchar(60)}>
);
```
Given a valid user email and BCrypt password hash combination, as well as fields for new name, changes the registered name of that user.
### user_update_password
```sql
CALL user_update_password(
    <{IN user_email varchar(255)}>,
    <{IN user_password varchar(60)}>,
    <{IN user_new_password varchar(60)}>
);
```
Given a valid user email and BCrypt password hash combination, and a new BCrypt password hash, changes the user password hash to the new hash.
# Surveys
## Participant Data Survey
### survey_pd_create
```sql
CALL survey_pd_create(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>,
    <{IN survey_pd_address_1 varchar(255)}>,
    <{IN survey_pd_address_2 varchar(255)}>,
    <{IN survey_pd_addr_city varchar(40)}>,
    <{IN survey_pd_addr_state varchar(2)}>,
    <{IN survey_pd_addr_zip varchar(10)}>,
    <{IN survey_pd_birthdate date}>,
    <{IN survey_pd_income decimal(15,2) unsigned}>,
    <{IN survey_pd_marital varchar(45)}>
);
```
Given a valid client ID and corresponding authentication code, and responses to participant data survey, records those responses for the corresponding user provided that no such survey response already exists.
### survey_pd_read
```sql
CALL survey_pd_read(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>
);
```
Given a valid client ID and corresponding authentication code, returns a user's participant data survey response if exists.
### survey_pd_status
```sql
CALL survey_pd_status(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>
);
```
Given a valid client ID and corresponding authentication code, returns a 2-field row result: whether the user has a recorded participant survey response and if it does, whether that response is user-generated (preseed=false) or preseeded (preseed=true).
### survey_pd_update
```sql
CALL survey_pd_update(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>,
    <{IN survey_pd_address_1 varchar(255)}>,
    <{IN survey_pd_address_2 varchar(255)}>,
    <{IN survey_pd_addr_city varchar(40)}>,
    <{IN survey_pd_addr_state varchar(2)}>,
    <{IN survey_pd_addr_zip varchar(10)}>,
    <{IN survey_pd_birthdate date}>,
    <{IN survey_pd_income decimal(15,2) unsigned}>,
    <{IN survey_pd_marital varchar(45)}>
);
```
Given a valid client ID and corresponding authentication code, and responses to participant data survey, updates those responses for the corresponding user provided a survey response already exists.
## Retirement Survey
### survey_rt_create
```sql
CALL survey_rt_create(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>,
    <{IN survey_rt_age int(10) unsigned}>,
    <{IN survey_rt_goal decimal(15,2) unsigned}>,
    <{IN survey_rt_curr_savings decimal(15,2) unsigned}>,
    <{IN survey_rt_employer_deposit double unsigned}>,
    <{IN survey_rt_lifetime_concern bit(1)}>,
    <{IN survey_rt_ss bit(1)}>
);
```
### survey_rt_read
```sql
CALL survey_rt_read(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>
);
```
### survey_rt_status
```sql
CALL survey_rt_status(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>
);
```
### survey_rt_update
```sql
CALL survey_rt_update(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>,
    <{IN survey_rt_age int(10) unsigned}>,
    <{IN survey_rt_goal decimal(15,2) unsigned}>,
    <{IN survey_rt_curr_savings decimal(15,2) unsigned}>,
    <{IN survey_rt_employer_deposit double unsigned}>,
    <{IN survey_rt_lifetime_concern bit(1)}>,
    <{IN survey_rt_ss bit(1)}>
);
```
# Simulation
## Session Management
### sim_session_create
```sql
CALL sim_session_create(
    <{IN token_client_id int(10) unsigned}>,
    <{IN token_auth_code char(40)}>,
    <{IN session_initial_balance decimal(15,2)}>,
    <{IN session_deposit_personal decimal(15,2)}>,
    <{IN session_deposit_work decimal(15,2)}>,
    <{IN session_deposit_salary decimal(15,2)}>,
    <{IN session_retirement_goal decimal(15,2)}>
);
```
### sim_session_status
```sql
CALL sim_session_status(<{IN token_client_id int(10) unsigned}>, <{IN token_auth_code char(40)}>);
```
### sim_session_close
```sql
CALL sim_session_close(<{IN token_client_id int(10) unsigned}>, <{IN token_auth_code char(40)}>);
```
## State
### sim_session_read
```sql
CALL sim_session_read(<{IN token_client_id int(10) unsigned}>, <{IN token_auth_code char(40)}>);
```
### sim_session_update
```sql
CALL sim_session_update(<{IN token_client_id int(10) unsigned}>, <{IN token_auth_code char(40)}>, <{IN user_inv_large_cap double unsigned}>, <{IN user_inv_small_cap double unsigned}>, <{IN user_inv_real_estate double unsigned}>, <{IN user_inv_international double unsigned}>, <{IN user_inv_bonds double unsigned}>, <{IN user_inv_cash double unsigned}>, <{IN user_inv_gold double unsigned}>);
```
## Market
### sim_market_read
```sql
CALL sim_market_read(<{IN token_client_id int(10) unsigned}>, <{IN token_auth_code char(40)}>, <{IN session_id INT(10) unsigned}>, <{IN max_history_size int(10) unsigned}>);
```
# Administration
## Metadata
### metadata_user_count
```sql
CALL metadata_user_count(<{IN token_client_id int(10) unsigned}>, <{IN token_auth_code char(40)}>);
```