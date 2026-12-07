---
name: tally-workout
description: Use Tally Workout tools when the lifter asks to review logged sets or planned days, or to plan, move, skip, log, or update workouts.
homepage: https://tallyworkout.app/connect/mcp
---

# Tally Workout

Setup (API key in `TALLY_API_KEY`): see the [package README](../../README.md).

## How to use the tools

- Call `get_training_context` first.
- Read with `get_workout_history`, `get_workout`, `get_planned_workout`, `get_exercise_progress` and `get_programs`.
- Match exercise names with `search_exercises` before planning.
- Plan on the dates the user names with `plan_workout_day` or `plan_workout_range`.
- Change a planned day with `update_planned_workout` or `move_planned_workout`. When the user will miss a day, use `skip_planned_workout`.
- Use `log_workout` only when the user asks to log a finished workout.
- Ask before `delete_planned_workout` or `delete_workout`.
- Days the user built or edited in the app are protected. Override them only when the user asks.

The user logs each set in the Tally Workout app on iPhone and Android.

Tool list: https://tallyworkout.app/connect/mcp
