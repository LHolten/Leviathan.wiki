We need to consider what the objective is in a Rocket League game:
* The objective is to win the game.
* The game is won if the agent's team makes the most goals.
* After every goal the game-state resets to one of several presets, i will call the time between these resets a sub-game.
* Because the game-state resets, actions taken in one sub-game don't effect the others.
* All types of play can be used on the sub-games individually, because winning the sub-games will win the total game.

A reward function for unbeatable play is not very useful, this is because it is not a gradient. A team is unbeatable or it is not. The total reward function for this would be:
`total_reward = goal_difference` for each sub-game where the agent plays against itself.

A reward function for perfect play is more useful. 
This is because perfect play is the best strategy against itself.
A 'best strategy' is like the top of a mountain, which means there is a slope we can climb.
In order to climb we need to measure the height of any strategy on the mountain of perfect play.
The total reward function that makes most sense for perfect play is:
`total_reward = goal_difference / time_played` for each sub-game where the agent plays against itself.
Notable is that the mountain will transform with the agent and that there might not be convergence.

There is a problem here as it's impossible to know when we have reached perfect play.
This is needed for my Machine Learning approach.
That's why i am considering a relative approach: every sub-game preset has a different difficulty, which represents ow hard it is to make a goal from that position.
This value is updated in the learning process.
And the `total_reward` is replaced by `total_relative_reward`.
So we have:
```
total_relative_reward = my_total_reward - opponent_total_reward
total_relative_reward = goal_difference / (time_played - preset_time)
```