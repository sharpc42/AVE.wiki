May 11, 2022
- Works correctly on Windows (if you follow above steps)
- Fixed error where correct filename format was not correctly identified (main.py)
- Fixed error where "max quantity" shortcut was only returning max of first time step for all time steps (artist.py)

June 22, 2022
- Added support for updating dependencies in a conda environment
- Fixed behavior inconsistency in setup.sh e.g., across different shells

June 24, 2022
- Improved handling of edge cases mainly with regard to file and problem names in various formats
- Added hack-y solution for handling density as conservation variable instead of primitive; more robust handling in the future intended for the future
- Added "--config" flag to force AVE to configure Athena if for example a previous config failed; AVE will see it as not needing a new config the next time and this seemed the simplest solution
- Made several edits to the "messages" file to clarify program flow as part of UX
- Some minor refactoring of main.py
- Turned overwrite okay prompt into a warning because a "no" response unintentionally ended the program and it's unlikely to be a user concern worth any complexity

September 22, 2022
- Fixed issue with detecting right output file extension