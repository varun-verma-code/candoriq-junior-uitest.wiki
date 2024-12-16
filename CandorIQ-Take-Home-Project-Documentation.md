## Summary 
Source: https://github.com/varun-verma-code/candoriq-junior-uitest/tree/beta  
Demo on YouTube: https://www.youtube.com/watch?v=bjsNK1y9KKI

- Every **task** was broken down into it’s **own branch**, e.g. task-01 has changes for the first task. Select the appropriate branch to view changes done for the respective task.
- task-06 was created to add NFR’s, e.g. design and style improvements, bug fixes, etc.
- All branches are eventually merged on to **beta**, which has all the functional and non-functional requirements. **Please use this branch to review the final work.**

## Task 1

**Expectation**: Add Salary and Bonus columns to the Employee page

**Solution**: Exposed the already existing data to the table by adding new objects to `ColumnDef`. Created a new helper method to convert amounts to USD.

## Task 2

**Expectation**: Make the Name and Salary column sortable.

**Solution**: This solution gradually evolved in order to make the code more structured. Implemented client side sorting by importing the getSortedRowModel function from TanStack table.

### Features added

1. To avoid sorting by all columns, the `enableSorting` property was set to `true` for **Name** and **Salary** and `false` for the others, within the `ColumnDef` array. 
2. The TanStack table dynamically added styles and icons to the columns, if the column’s `getCanSort()` was `true`
3. To make any column in any table sortable, you can set the `enableSorting` flag to true which will take care of sorting and styling for the column.

### **Challenges**

1. However, this approach requires users to explicitly disable the `enableSorting` flag for every column that is displayed in the table which could cause issues in future or rework for developers
2. Another challenge with this approach was that the styles for justified applied to the header weren’t dynamic, and all properties were left aligned. Worked well with strings but sorting numbered columns didn’t have a great UX because the headers weren’t aligned with the numerical values underneath.  

Both the challenges were later tacked under Task 6
## Task 3

**Expectation**: Toggle between bonus columns, displayed in USD and percentage

**Solution**

- A new computed column, `bonus_percent` was added to the `ColumnDef` . This displayed the column by default in the table.
- A checkbox was added above the table, and the onClick event was used to toggle the visibility of the `bonus` and `bonus_percent` column.
- The first page load would still show both columns, so the `default` visibility for `bonus_percent` column was set to `false`
- The checkbox displayed on the Jobs page as well. So a flag was added to show the **checkbox** only if the table contained a `bonus` column. Depending on future builds, this consideration could be made based on page URI, etc.

## Task 4

**Expectation**: Add a search capability to to filter based on employee and jobs data in both pages.

**Solution:** TanStack’s Global Filtering feature was used to implement this requirement. A case-insensitive filter function (includesString) was chosen to filter data. 

## Task 5

**Expectation**: Add a new navigating button to Jobs table for each row, to open a details page with a table listing all employees who have that job.

**Solution:** The Employee table was repurposed to displayed the employees selected on the Jobs page.

- The Employees page was modified by introducing a searchParam in the URI, to filter data based on jobId. The existing employee search query was modified to add a filter for `job_id` being equal to the `jobId` passed in the URI.
- The Jobs table was modified to add a new column, that had a link to navigate users to the Employees table and passing the selected jobId as a searchParam in the URL

**Other considerations**

Create a completely new page for listing employees on a job. Or a modal window that only lists employee names. Another option while reusing the current Employee page, but append the Job Name after Employee header, e.g. **Employee > Software Engineer**, by getting the Job Name based on the URI search param. And when no search params are displayed, the default page name is Employees.

## Task 6

The following NFR’s were identified and implemented within the application

1. **Custom ColumnDef implementation to align the headers with data**
    - To align the header text with the data text underneath, the base `ColumnDef` was **extended** to create a new `CustomColumnDef`, that included a new **optional** parameter, `headerAlignment` that could be used to set the alignment for the header text
    - The TanStack table header looks for the `headerAlignment` in the column definition, and justifies the header appropriately
    - **Default** justification was set to `left` if no value was passed for `headerAlignment`. The prevents the user from manually setting the property for every column which would be unnecessary.
2. **Sidebar overlapping table data**
    - When the sidebar was made visible, it overlapped the table data and making some part of the data invisible to the user
    - Upon debugging, it was discovered that the table’s relative viewport property was causing the issue. Removing the property and allowing the table’s parent container to stretch out across the available width and height of the screen resolved the issue and create a better UX
    - All data within the table is now visible, irrespective of the sidebar, whether it’s visible or hidden  
There were 2 design approaches that I considered.  
        - Full page table with scrollbar  
![full-screen](https://github.com/user-attachments/assets/985a71a2-6878-48a2-bf98-f7f8b03e8c8c)  
        - 80% of viewport height  
![vh-relative](https://github.com/user-attachments/assets/0fb621a0-49bc-4992-9fc0-eac59b74a33a)  
    I decided to pick the latter, because it gave me the option to add pagination at the bottom, if the content grew over time.

3. **Reduce overhead of setting enableSorting for each field**
    1. By introducing the sorting on tables, all the columns were sortable by default unless disabled
    2. The columns in the Jobs page were also sortable, even though they weren’t explicitly called out in the functional requirements
    3. The default for the enableSorting was overridden from true to false; to reduce the overhead of disabling it for every field. Only fields that required sorting would have to be explicitly set. This works across all pages.
    4. `enableSorting` flags were **removed** for all columns in the Employee table, since they were no longer needed.
4. **Loading skeleton files for better UX**
    1. The Employees and Jobs pages were often slow to load, specially during the first time rendering
    2. The default loading message was replaced with a **skeleton** and used as a `fallback`, using `Suspense` for both, the Employees and Jobs pages

## Other Considerations

1. TBD: Make the Bonus and Bonus % toggle by clicking on the column itself, by showing the `$ | %` icon
2. TBD: Different search placeholders for both pages. Depending on the page/URI, the search bar could have different suggestions based on the content and what is searchable.
3. TBD: Reduce search to a few columns in the table, in case the table size grows and we need to optimize
4. TBD: View Employees - create a completely new page for listing employees on a job. Or a modal window that only lists employee names. Another option while reusing the current Employee page, but append the Job Name after Employee header, e.g. **Employee > Software Engineer**, by getting the Job Name based on the URI search param. And when no search params are displayed, the default page name is Employees.

## Suggestions

1. It would be nice to include a `.prettierrc` or similar configuration in the project, to standardize coding practices. While I tried to create one, it cause a lot of inconsistencies with single and double quotes being used within the project. Having a common project linting config will ensure consistency across all members.
2. The setup guidelines were great and everything worked like a charm, except I encountered a minor hiccup. `supabase start` returned the following error ERROR: column "provider_id" of relation "identities" does not exist (SQLSTATE 42703). I commented out portion of the INSERT query in order to progress further. Would be nice to validate if other users have come across similar issues, to avoid blockers. Apart from that, everything else was pretty smooth.
    
    **Debugging steps**:
    
    1. Comment out this query from the `seed.sql` file. Then run `supabase start` that goes through. 
        
        ```sql
        -- INSERT INTO
        --     auth.identities (
        --         id,
        --         user_id,
        --         provider_id,
        --         identity_data,
        --         provider,
        --         last_sign_in_at,
        --         created_at,
        --         updated_at
        --     ) (
        --         select
        --             uuid_generate_v4 (),
        --             id,
        --             id as user_id,
        --             format('{"sub":"%s","email":"%s"}', id::text, email)::jsonb,
        --             'email',
        --             current_timestamp,
        --             current_timestamp,
        --             current_timestamp
        --         from
        --             auth.users
        --         where
        --           email LIKE '%@example.com' -- here
        --     );
        ```
        
    2. Login to the dashboard and navigate to the auth schema and view the identities table. The column `provider_id` does not exist in the table. When running the web application and logging in with sample user, the system does not show any data and throws an error.
        
        
       ****![table_definition](https://github.com/user-attachments/assets/80152240-0dfe-40a8-9f7f-54b4106c8c4b)

        
    3. Uncomment the identity query in Step (i) and only uncomment the adding of the `provider_id` column, as shown below.
        
        ```sql
        INSERT INTO
            auth.identities (
                id,
                user_id,
                --provider_id,
                identity_data,
                provider,
                last_sign_in_at,
                created_at,
                updated_at
            ) (
                select
                    uuid_generate_v4 (),
                    id,
                    --id as user_id,
                    format('{"sub":"%s","email":"%s"}', id::text, email)::jsonb,
                    'email',
                    current_timestamp,
                    current_timestamp,
                    current_timestamp
                from
                    auth.users
                where
                  email LIKE '%@example.com' -- here
            );
        ```
        
    4. Execute `supabase db reset` and then try to login from the interface and you’ll be able to login and see the data.