Welcome to the snowflake_code wiki

storage integration in snowflake

CREATE OR REPLACE STORAGE INTEGRATION clouder
TYPE = EXTERNAL_STAGE
STORAGE_PROVIDER = 'AZURE'
ENABLED = TRUE
AZURE_TENANT_ID = ''
STORAGE_ALLOWED_LOCATIONS = '

desc storage integration clouder;

creating the snowflake staging object

CREATE OR REPLACE STAGE STAHER
URL='azure://files111.blob.core.windows.net/azurefiles'
STORAGE_INTEGRATION=clouder
File_format= (TYPE='CSV');

list@external_stage_object

notification integration

CREATE NOTIFICATION INTEGRATION <integration_name>
  ENABLED = true
  TYPE = QUEUE
  NOTIFICATION_PROVIDER = AZURE_STORAGE_QUEUE
  AZURE_STORAGE_QUEUE_PRIMARY_URI = '<queue_URL>'
  AZURE_TENANT_ID = '<directory_ID>';

DESC NOTIFICATION INTEGRATION <integration_name>;

snowflake_external_table

CREATE OR REPLACE EXTERNAL TABLE ext_table
 INTEGRATION = 'MY_NOTIFICATION_INT'
 WITH LOCATION = @mystage/path1/
 FILE_FORMAT = (TYPE = JSON);

create warehouses
CREATE WAREHOUSE my_warehouse 
WITH WAREHOUSE_SIZE = 'X-SMALL';
alter warehouse
ALTER WAREHOUSE my_warehouse 
SUSPEND;
START WAREHOUSE my_warehouse;
SUSPEND WAREHOUSE my_warehouse;
DROP WAREHOUSE my_warehouse;

copy command in snowflake
COPY INTO employees
FROM @my_stage/file.csv
FILE_FORMAT = (TYPE = 'CSV');

grant:
GRANT SELECT ON TABLE employees TO ROLE analyst;
revoke:
REVOKE SELECT ON TABLE employees FROM ROLE analyst;
role
CREATE ROLE data_analyst;
share 
CREATE SHARE my_share;
alter table
ALTER SHARE my_share ADD TABLE employees;

7. Cloning and Time Travel Commands

CREATE CLONE: Clones a database, schema, or table instantly.

sql
Copy code
CREATE CLONE employees_clone FROM employees;
TIME TRAVEL: Retrieves data from a specific point in time.

sql
Copy code
SELECT * FROM employees AT (TIMESTAMP => '2023-01-01 00:00:00');










 

