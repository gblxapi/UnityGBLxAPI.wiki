# Creating a Sisense Elasticube for GBLxAPI Data

This document will walk you through the process of creating an incremental-building Elasticube to pull all of the GBLxAPI data associated with your organization. Filtering by LRS will take place during Dashboard creation.

## Setup

1. Open Sisense Elasticube Manager and click 'New Elasticube' to enter a name.

    NOTE: Try to keep the Elasticube name short (< 8 characters) to prevent filename issues later on.

1. In the empty Elasticube, click 'Add Data' -> 'Generic ODBC Driver'

1. Select your configured ODBC Driver and click 'Test Connection'. Once you've connected successfully, click 'OK'.

1. The window that opens will contain a list of tables in the connected database. For each table that you want to import, you will need to use custom import SQL to enable incremental building and restrict the cube to pull only data for your organization.

    To apply the SQL, click the checkbox next to the table you wish to import, then click 'Edit...' -> 'Manual Query Input' and paste in the given query.

    **IMPORTANT**: In order to perform incremental builds on tables with special characters (eg. ":", "/", "!"), you must apply the import SQL for that table to any arbitrary unused table without special characters in the name (eg. "clients", "dashboards"). It does **not** matter which table you apply it to; Sisense will pull from the table specified in your query's SELECT statement. You can rename the table in the Elasticube after import.

    The queries for all default GBLxAPI tables are given below:

    ```sql
    /* Statements */
    SELECT a.*, b.title
      FROM [statements] a
      JOIN [lrs] b on a.lrs_id = b._id
     WHERE [statements].organisation = ( SELECT [organisations]._id
                                         FROM [organisations]
                                         WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Result */
    SELECT a.*, b.timestamp
      FROM [statements_result] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Result Score */
    SELECT a.*, b.timestamp
      FROM [statements_result_score] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Context Activities: Parent */
    SELECT a.*, b.timestamp
      FROM [statements_contextActivities_parent] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Context Activities: Grouping */
    SELECT a.*, b.timestamp
      FROM [statements_contextActivities_grouping] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Context Activities: Category */
    SELECT a.*, b.timestamp
      FROM [statements_contextActivities_category] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Single-Field Extensions */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Domain */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/domain] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Subdomain */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/subdomain] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Skill */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/skill] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Topic */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/topic] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Focus */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/focus] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Action */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/action] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Grade */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://w3id&46;org/xapi/gblxapi/extensions/grade] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* Common Core */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_http://www&46;corestandards&46;org/] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )

    /* C3 Framework */
    SELECT a.*, b.timestamp
      FROM [statements_extensions_1_https://gblxapi&46;org/c3] a
      JOIN [statements] b ON a._id=b._id
     WHERE b.organisation = ( SELECT [organisations]._id
                                FROM [organisations]
                               WHERE [organisations].name = '<YOUR ORGANISATION NAME>' )
    ```

1. After import, there are four steps to follow for each table in the Elasticube:
    1. Drag from the _id field of [statements] to the _id field of the table to create a connection.
    2. Hover over the table and click the 'Additional Preferences' arrow in the dropdown that appears. Under 'Build Behavior', check 'Accumulate Data'.
    3. Click on the 'timestamp' field of the table and, in the window that appears, check 'Is Accumulated By'.
    4. Rename the table to something easily identifiable for dashboard creation.

1. Finally, navigate to the top bar of the Elasticube and click 'Build'. Make sure 'Build Entire Elasticube' is checked, then click 'Build'. Kick back and relax while Sisense chugs along and pulls your data up!

1. Every time you want to do a build, ensure 'Build Entire Elasticube' is checked.
