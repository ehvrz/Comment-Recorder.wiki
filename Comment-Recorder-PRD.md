General Definition

1. The comment recorder will record deleted comments from selected politicians 
2. The purpose is to expose comments which the politicians deleted from their pages, which are funded by the public.

Requirements:
1. The "pages to peak" will be configurable.
2. On each page, the program will scan posts and their comments, and document them.
3. The application will scan frequently the posts and their comments according to the definitions below, and will tag deleted comments. 
4. Scan definitions:
    - Scan only posts that were published in the last 72 hours.
    - To preserve API calls - Don't scan between 2:00 and 7:00 AM IST.
    - In the 0-3 following hours to the post release, scan every 2 minutes.
    - In the 3-48 hours - scan every 10 minutes.
    - In the 48-72 hours - scan every 1 hour.

Output:
1. The output will be a table with the following columns, for ALL the posts together.
   - Scan timestamp (IST)
   - Page URL / Page name
   - post
   - Post timestamp (IST)
   - Comment's timestamp (IST)
   - Comment's user name
   - Comment's user_id
   - Comment's content
   - Comment_id
   - "deleted" tag (True=deleted, false=exist)
2. The table will be sent as CSV to a dedicated email list.

Technical explanation:
1. The application will request the API, for a specific page, all the posts from the last 72 hours
2. Then it will ask the posts' comments from the last 72 hours OR 2000 comments (comments page max comments amount).
3. If there are more than 2000 comments, it will ask comments from the next comments page.


Gaps / Open issues:
1. We can't say if the user deleted the comment or the host. 
    - We can ask the users
    - We can estimate
2. How to prevent application block due to too many API calls
    - Need a Facebook application with more than 100 users.
    - Work from fake profile? Easy for Facebook to recognize this..
3. QA
    - Need to check if we are reporting "deleted" on comments that weren't deleted
    - 
