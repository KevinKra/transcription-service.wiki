### june 19, 2022

- I've been working through the project trying to update and resolve my dependencies in an effort to more or less get a clean slate working. It has required a decent amount of effort but it feels well worth it since I'm able to revisit a lot of older components and get up to speed. 

- As of writing, it seems like there is a memory leak with my `<SelectMedia/>` component, running my tests (a few times) appears to cause some sort of behavior that bottlenecks my laptop and forces me to restart my computer. The console message below (screenshot) provided a lead in regards to how to fix it, though despite adding that flag to my jest command, I did not receive any useful information. As of now, I've decided to comment out the entire suite of tests for `<SelectMedia />`. Starting these tests over will help me refamiliarize myself with the component and hopefully incrementally resolve this leak.

 
![Screen Shot 2022-06-19 at 7 08 53 PM](https://user-images.githubusercontent.com/43081008/174544632-f68c4cf4-9e2b-472d-b9ee-d7027901ed3a.png)
 
- Other efforts today mostly resolve towards DRYing up the code between my tests and actual files. Most noticeably, I'm not exporting `data-testid` variables from the components and importing them into the tests. Figured it makes sense to have them there on the component as opposed to abstracting away into the test suites. 

### june 20, 2022

read: [write fewer longer tests - kent c. dodds](https://kentcdodds.com/blog/write-fewer-longer-tests)

Reading "Write fewer longer tests" left me with some interesting observations. 
- First, he uses a different package: `import {render, wait, cleanup} from '@testing-library/react/pure'` as opposed to hitting the `/react` folder. I wonder if that means there are two different versions?
- Second, he uses a `let utils` declaration at the top of the suite to avoid re-rendering the component in every single test. It's a pattern I'm familiar with, but so far failed to leverage in my RTL tests.
- He uses a `mockResolvedValueOnce` and a `jest.resetAllMocks()` functions in a `beforeAll` and `afterAll`
- You shouldn't break down your tests into isolated assertions because ... The tests are not at all isolated, Mutable variables are shared between tests, and Asynchronous things can happen between tests resulting in you getting act warnings.
- rtl `screen` can detect the current render? ie `screen.getByRole`.
- **we've violated that "one assertion per test" rule, but that rule was originally created because testing frameworks did a poor job of giving you the contextual information you needed to determine what was causing your test failures.**
- "I should note that I wouldn't recommend rendering the same component multiple times in a single test block (re-renders are ok if you're testing what happens on prop updates for example)."

### june 21, 2022

read: [common mistakes with react testing library - kent c. dodds](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)

I'm still not entirely sure what is causing the memory leak. I know from my interactions, that it _only_ happens (_sometimes_) when my `SelectMedia` component is included within the testing suite. Though, I'm still not sure what's triggering it. I have a few ideas:
  - `--verbose` flag in `jest` command triggers some sort of wonky behavior that causes a behavior leak.
  - `react-hook-forms` `watch` command might be causing issues. https://github.com/react-hook-form/react-hook-form/issues/6830
  - there could be some sort of clean-up operation not kicking off either in the component or API calls.
I have also continued focusing on rebuilding the `SelectMedia` component's test for two reasons, to refamiliarize myself with RTL and also try to debug the memory leak.
In regards to the rewriting of the tests, I've followed the pattern described in the "Write fewer longer tests" blog linked above. My code feels significantly more readable.