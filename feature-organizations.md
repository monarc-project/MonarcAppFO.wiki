# Objective

Add way to create (virtual) organizations in MONARC.  
This will be a first step before merging the back office with the MONARC
software.


# Specifications

## Database model

### Organization

An organization is basically composed of users.
These users can share different risk analysis with different levels of
permission.

An organization would benefit from MONARC common models, but also will be able
to use custom models.

The administrator of an organization will be able to manage:

- the organization name;
- the organization custom logo;
- custom templates for the deliveries.

A user can be the member of several organizations.


Actually a _Client_ object in the back office is defined by the following
attributes:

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


We should merge _Client_ object in the new _Organization_ object defined with
the following attributes:

- id
- name
- logo_id
- templates
- users
- anrs
- models (previously _model_id_, we now have a list of models available for an organization)
- first_user_firstname
- first_user_lastname
- first_user_email
- creator
- createdAt
- updater
- updatedAt

_proxyAlias_ and _server_id_ attributes are now useless.

Below, the corresponding diagram:

[[/images/organization/organization.png]]

We should consider to replace _first_user_firstname_, _first_user_lastname_ and
_first_user_email_ by a relation to a User object. The downside is that this
contact user should of course be present in the database.

### Models

A model could have:

- an owner;
- a visibility attribute (public/private);

It could be possible to copy a (public) model.


## User interfaces

Directly impacted user interfaces

- knowledge base view (already present in MONARC FO);
- organization administration view (new view);


The views to manage servers and the clients are now useless.



# Migration

Former clients will become the new MONARC organizations.  
For current MONARC installations with a back office, this means that each client on the different FO servers will be migrated as an Ornganization in a **single** MONARC instance.