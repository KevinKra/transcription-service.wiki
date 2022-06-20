### june 20, 2022

- I've been working through the project trying to update and resolve my dependencies in an effort to more or less get a clean slate working. It has required a decent amount of effort but it feels well worth it since I'm able to revisit a lot of older components and get up to speed. 

- As of writing, it seems like there is a memory leak with my `<SelectMedia/>` component, running my tests (a few times) appears to cause some sort of behavior that bottlenecks my laptop and forces me to restart my computer. The console message below (screenshot) provided a lead in regards to how to fix it, though despite adding that flag to my jest command, I did not receive any useful information. As of now, I've decided to comment out the entire suite of tests for `<SelectMedia />`. Starting these tests over will help me refamiliarize myself with the component and hopefully incrementally resolve this leak.

 
![Screen Shot 2022-06-19 at 7 08 53 PM](https://user-images.githubusercontent.com/43081008/174544632-f68c4cf4-9e2b-472d-b9ee-d7027901ed3a.png)
 
- Other efforts today mostly resolve towards DRYing up the code between my tests and actual files. Most noticeably, I'm not exporting `data-testid` variables from the components and importing them into the tests. Figured it makes sense to have them there on the component as opposed to abstracted away into the test suites. 