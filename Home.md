Welcome the technical guide for Media Cloud!

# Where to start
* [Frontend System Diagram](https://github.com/mitmedialab/MediaCloud-Web-Tools/blob/main/doc/MC%20Front-End%20Systems%20Diagram.pdf)
* [Release process](https://github.com/mitmedialab/MediaCloud-Web-Tools/blob/main/doc/releases.md)
* [[Bug Triage|Bug-Triage]]

# Tips

## Need to alert users of problems?
Set the environment variable `SYSTEM_WARNING` to a string to show the warning banner. Set it to an empty string to disable the warning.

```
dokku config:set mc-explorer SYSTEM_WARNING="Scheduled maintenance in progress. The tooling will be unstable in the meantime."
```

## Need to stop users from making queries?
Set the environment variable `MAINTENANCE_MODE` to `1` to show the construction gif and disable queries.

## Source Manager's country list is out of date?
If Source Manager's country list is out of date, run `python -m scripts.generate_country_collection_hierarchy` and commit the updated country list.