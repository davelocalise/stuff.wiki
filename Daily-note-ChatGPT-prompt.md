Writing a prompt for ChatGPT to write the code to enable a daily note on https://da.vebrig.gs/

***

I would like a script to include in the functions.php file of my wordpress site to do the following:

Combine all the content from posts in the custom post type micropost that do not have a value in the field _included_in_daily_note into a new standard wordpress post. This post should be titled '📅 Daily for for' followed by the date in the format day, month, year. 

The micropost content should be ordered with the earliest at the top of the post and the latest at the bottom. At the end of each micropost should be a link to the original micropost entry, with the visible text being 'Original post'. The content of each micropost should be separated by a horizontal line. 

The new post should be tagged with all the terms that the individual microposts were tagged with. The post should be in the category ID 29. Each micropost included will have the post ID of the daily note inserted into their _included_in_daily_note fields. The post should have the draft status and the author should be the user with the username 'davebriggs'. 

The script should be triggered by a button in a new widget on the wordpress dashboard. This widget is called 'Daily Note Summary' and features the details of the last time the script was run: the date and time it was run, and how many microposts were included, along with a link to the relevant daily note post. Underneath that is the button to trigger the script, labelled 'Run script now'.

In the micropost listing in the wordpress admin, add a column for the note id that the micropost has been collated into (or blank if it hasn't yet). Also displays the content of each micropost in a new column in the admin micropost list

in my wordpress theme, print the data and time of publishing a micropost in the space where a title would normally be. I am using the generatepress theme





