Sometimes objects that have started accessioning fail part way and and it is easier to just start over again instead of fixing the problem. This requires "resetting" the current version (which could be the initial/first version) in accessioning by deleting some active workflows, removing content from workspace directories, etc.  A rake task is provided for this purpose, both for a single druid or for a set of druids provided in a CSV file.  In both cases, some checks are performed first to ensure the version of the druids are "resettable" (i.e. not fully accessioned yet).

To run for a single druid, on the DSA app server:

```
RAILS_ENV=production bundle exec rake cleanup:stop_accessioning['druid:ab123bc4567']
```

You can add `:dryrun` if you want to view output only and not actually perform the actions:

```
RAILS_ENV=production bundle exec rake cleanup:stop_accessioning['druid:ab123bc4567',:dryrun]
```

In both cases, a confirmation prompt is provided and then checks are performed before any actions are run.

To run a set of druids, create a CSV/txt file with no header and one druid per line. Then, on the DSA server:

```
RAILS_ENV=production bundle exec rake cleanup:bulk_stop_accessioning['tmp/druids.csv']
```

You can also add `:dryrun` if you want to view output only and not actually perform the actions (same as above for single druid).
