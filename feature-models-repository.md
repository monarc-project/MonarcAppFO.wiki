# Presentation

The goal is to develop a tool to manage MONARC models (JSON) through a simple Web interface (form).  
The models should be validated with JSON schemas.

This will be a separated component of MONARC. And ideally also used for the MISP models.


## Requirements

- JSON models for MONARC and MISP;
- validation of JSON models with JSON schema
- REST API;
- friendly Web user interface to update models.




# Rationale and Goals

- improve the sharing aspect of MONARC;
- tool for the MONARC club.


# Technologies

The tool should preferably be developed with a Python back-end (for example with Flask).  
Database: SQLAlchemy. Evaluate the pros/cons of using MongoDB (MongoEngine)  
HTML/JavaScript for the front-end. Some ideas:
- http://jsoneditoronline.org/
- https://github.com/jdorn/json-editor/
