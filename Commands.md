These are all of the commands available in the current version of the RuleKeeper Discord bot and what they do.

&nbsp;

## Moderation

    /ban
        Bans a user from the server
    /unban
        Unbans a user from the server
    /deafen
        Deafens a user in a voice channel
    /undeafen
        Undeafens a user so they can hear and talk again
    /kick
        Kicks a user from the server
    /softban
        Bans and immediately unbans a user to delete all of their messages
    /timeout
        Timeouts a user so they can't send messages for a certain amount of time
    /untimeout
        Untimeouts a user so they can send messages again
    /warn
        Adds a warning to a user
    /unwarn
        Removes a warning from a user
    /warnings
        Shows the amount of warning a user has and what the reason for the warn is

## Utilities

    /create_command
        Creates a custom command
    /delete_command
        Deletes a custom command
    /messages
        Shows the amount of messages a user has sent in the server
    /purge
        Purges messages
    /purge_after
        Purges messages after a certain message ID with an optional count
    /setlogchannel
        Sets the logging channel if you don't want to set it in the dashboard

## Leveling

    /level
        Shows a users current level, XP, roles, and amount of XP needed to get to the next level
    /leaderboard
        Shows the users with the highest levels.
    /setlevel
        Sets a users level
    /setxp
        Sets a users XP
    /add_xp
        Adds XP to a user

## Debug

    /safe_sync_command (disabled in code)
        Safe command sync
    /checkcmds (disabled in code)
        Verify command registrations
    /command_debug (disabled in code)
        Verify command registrations
    /list_commands
        Shows a big list of all global and custom commands available
    /backfillmessages (disabled in code)
        Backfill historical message counts
    /sync (disabled in code)
        Force command synchronization
    /command_count (disabled in code)
        Show registered command counts
    /dbcheck (disabled in code)
        Check database command entries