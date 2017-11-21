# Purpose & objectives

Add way to create organizations in MONARC.
This will be a first step before merging the back office with the MONARC software.


An organization is basically composed of users.
These users can share different risk analysis with different levels of permission.

A user can be the member of several organizations.

The administrator of an organization will be able to manage:

- the organization name;
- the organization custom logo;
- custom templates for the deliveries.


[[/images/organization/organization.png]]


Actually a _Client_ object is defined by the following attributes:

- id
- model_id
- server_id
- logo_id
- name
- proxyAlias
- contact_email
- first_user_firstname
- first_user_lastname
- first_user_email
- creator
- createdAt
- updater
- updatedAt


We should merge _Client_ object in the new _Organization_ object defined with the following attributes:

- id
- name
- logo
- templates
- users
- anrs
- models
- contact_email
- first_user_firstname
- first_user_lastname
- first_user_email
- creator
- createdAt
- updater
- updatedAt