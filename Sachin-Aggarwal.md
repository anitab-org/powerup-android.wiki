# Sachin
## Short Bio

I am a pre-final undergraduate at Maharaja Agrasen Institute of Technology, Delhi. I am passionate about coding, designing, and developing things that are impactful. I believe, there is a huge relation between real life problems and a code snippet that we write. One thing I love more than programming is music, which I simply can't resist  :-)

## Profile Links

[Gmail](sasachin04@gmail.com) | [My Blog](codingblazer.blogspot.in) | [GitHub](https://github.com/codingblazer) | [LinkedIn](https://www.linkedin.com/in/sachin-aggarwal-82794a81/) | [HackerRank](https://www.hackerrank.com/sasachin04?hr_r=1) | [Website](http://codingblazer.azurewebsites.net/) | [Play Store](https://play.google.com/store/apps/developer?id=Sachin+Aggarwal+and+Himanshu+Singhal) | [Facebook](https://www.facebook.com/Sachinaggarwal1996) | [Resume] ()

## GSoC17 Project Proposal

Please find my proposal [here](https://docs.google.com/document/d/1D6OP2k0m-ppLym2uviofZTI2kHwdJgyi_KNEL6qlfVM/edit?usp=sharing) 

### Community Bonding Period 

- Gathered requirements, tasks and modified the timeline with the help of mentors.
- Revisited the codebase, understood some remaining parts and made notes for my understanding.
- Added differences between the iOS and Android version for the team, so we can bring both in sync.
- Had a 1-on-1 meetings with every Android Mentor where I got to know them, their experience and expertise.
- Had a multiple all-team meetings (Android,iOS,Design) where we did team bonding activities, discussed project and finalised the future work.

### Weekly Status Report for Week 1 (May 30 - June 6)


**What have you accomplished this week (list specific items accomplished)?**

- Solved #371 - Items already owned by player were available for buying again in the store. I updated database to disable re-buying of already owned items and marked them with "Already Paid" Label. 
- Solved #361 - Earlier, player avatar was static. I modified the database so that avatar will change as per the items bought by her from the store.
- Solved #372 - Earlier game used to end before it's actual completion. I solved some mistakes in database code to resolve this.
- Solved #378 - Game have some sample scenarios which used to open sometimes. I solved some mistakes in database code to resolve this.
- Solved #367 - Added support for all screen sizes in Dressing Room 
- Solved #377 - Final Avatar Screen not updated after buying items from store. I solved this by rollbacking the PR responsible for this. 
- Solved #375 - Back functionality was not working. I solved this by rollbacking the PR responsible for this.

**What issues or roadblocks have you encountered this week?**

No

**Have they been resolved, and if so, how?**

No

**Do any of the issues or roadblocks still exist and what steps have been taken to resolve them?**

No

**Is further assistance necessary to resolve existing issues?**

No

**What do you plan to accomplish next week?**

I plan to add Home, Hospital, School and Library scenarios to the game.

**How does your progress compare to your project schedule?**

It's right on plan.

***
### Weekly Status Report for Week 2 (June 6 - June 13)

**What have you accomplished this week (list specific items accomplished)?**

- #389, #401 - Added 4 scenarios to the Game - Hospital Visit, Library Scenario, Home Scenario, Sex Scenario. I did this by converting the flowcharts into mappings as per database structure and filling them into database. 
- #403 - Added Buttons to the Game Completion Screen for navigating to Store or Map.

**What issues or roadblocks have you encountered this week?**

- Some of the scenarios had too much content which was going out of the scope and there was no Scrollview in the layout. Scrollview was required only for upper half and not for Powers Bar on lower half. Now, Android scrollview can always have only one direct child. The problem was, current root was relative layout with views from upper and lower half linked to each other. I needed to take all upper half views and put them into one container and then apply Scrollview to it but this broke the relative links between upper and lower half views. This resulted in disoriented UI.   

- While adding the content to the .csv file, all entries of database had to be separated by a comma. Some of the content that had to filled in this database had commas in them which resulted in wrong format. Since it was .csv file, there was no way to debug and took lot of time to figure out the mistake.

- I was adding data into .csv file row-wise. At last row, as usual I pressed enter which created a new line. This new blank line could not be read by database resulting in wrong format error. Since new line couldn't be seen at last and with no direct way to debug .csv file, identifying problem was very difficult.


**Have they been resolved, and if so, how?**

Yes, I solved them all.

- I restructured the layout (which was huge) from scratch. Even here, it required a few iterations to achieve the older UI look.
- I went through .csv data and found the mistake. I changed the content so as to remove commas from them.
- I went through all the content multiple times with no success. I made function on database side to parse the incoming data and print it. There, I realised my mistake.

**Do any of the issues or roadblocks still exist and what steps have been taken to resolve them?**

- The Issue for adding the Store Scenario was not needed. The issue was closed after discussing with mentors.

**Is further assistance necessary to resolve existing issues?**

No 

**What do you plan to accomplish next week?**

I plan to work on Minesweeper Game for the next week.

**How does your progress compare to your project schedule?**

It's right on plan.