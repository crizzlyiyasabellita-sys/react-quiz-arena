# React Quiz Arena: Answers

Name: Crizzly Iya V. Sabellita
GitHub username: crizzlyiyasabellita-sys

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

## Part B · Predict, then run

P1: B, because React Strict Mode in development runs the effect setup twice, causing two requests for questions.json.
Actually: Two requests may appear because Strict Mode runs the effect twice in development.

P2: B, because the fetch fails when question.json does not exist, and the catch block sets the status to error.
Actually: The page displays "Could not load the questions."

P3: C, because the reducer throws an error when it receives the unknown action type 'strat'.
Actually: The page goes blank and the Console shows an error about the unknown action.

P4: A, because "A string of HTML" is the wrong answer, so no points are added. The selected option turns red, the correct option turns green, and the other options fade.
Actually: The score stays at 0 / 120, and the options change colors to show the correct and incorrect answers.

P5: B, because nextRef.current is null when the click handler runs. React has not rendered the Next button yet.
Actually: The Next button appears but is not focused, and the Console shows an error about null.

P6: B, because when the game finishes, the Timer component is removed. React runs the effect cleanup, which clears the interval.
Actually: The interval stops when the Timer component is removed.

P7: B, because removing the cleanup leaves the previous interval running. React Strict Mode also runs the effect setup twice in development, so two intervals count down at the same time.
Actually: About two seconds disappear for every real second.

P8: B, because each call to useLocalStorage creates its own independent React state. The components do not automatically share state.
Actually: The other component does not show the new score immediately.

P9: B, because the leaderboard renders three times while typing "Ana" character by character, and sorting runs on every render before useMemo is added.
Actually: Sorting is logged three times.

P10: B, because Header is outside SettingsContext, so useContext receives the default value null. Reading difficulty from null causes an error.
Actually: The page goes blank and the Console says it cannot read difficulty of null.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1: 
What I saw: Clicking the Bonus +5 XP button did not correctly add 5 XP.
Why it happened: The loop repeatedly used the same outdated state value when calling setXp.
How I fixed it: I used a functional state update: setXp((prevXp) => prevXp + 5).

Bug 2:
What I saw: The bonus function ran when the component rendered instead of waiting for a button click.
Why it happened: I used onClick={giveBonus()}, which immediately called the function.
How I fixed it: I changed it to onClick={giveBonus} so React executes it only when the button is clicked.

Bug 3:
What I saw: Newly earned badges did not reliably appear in the player card.
Why it happened: I directly modified the badges array using push() and reused the same array reference.
How I fixed it: I used the spread operator and a functional state update to create a new array.

Bug 4:
What I saw: An unexpected value could appear when there were no badges.
Why it happened: I used badges.length &&, which can return the number 0 instead of false.
How I fixed it: I changed the condition to badges.length > 0 && to ensure the badge list only appears when badges exist.

Bug 5:
What I saw: The linter displayed a warning about creating components during render.
Why it happened: I declared NameField inside PlayerCard, causing the component to be recreated during rendering.
How I fixed it: I moved NameField outside PlayerCard and passed name and setName as props.