# Database Schema

## Users

column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_one carts`


## Pharmaceutical Companies

column name | data type | details
-- | -- | --
id | integer | not null, primary key
company_name| string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
license_number | integer | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* index on `company_name, unique: true`
* index on `email, unique: true`
* index on `license_number, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many medications`

## Medications

Column Name | Data Type | Details
-- | -- | --
id | integer | primary key
name | string | not null, indexed
description | text | not null
category | text | not null
price | float | not null
pharmaceutical_company_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

`belongs_to pharmaceutical_companies`
* index on `name, unique: true`
* index on `category`
* index on `price`
* index on `category`

## Carts

Column Name | Data Type | Details
-- | -- | --
id | integer | primary key
shopper_id | integer | not null, indexed, foreign key
medication_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `has_many medications`
* `belongs_to users`
* shopper_id references users



## Reviews

column name | data type | details
-- | -- | --
id | integer |  
buyer_id | integer | not null, foreign key, indexed
medication_id | integer | not null, foreign key, indexed
rating | integer | not null
review | text | not null
created_at | datetime | not null
updated_at | datetime | not null

* `belongs_to users`
* `belongs_to medications`


***

***
