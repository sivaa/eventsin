# Eventsin

Eventsin is a Django project that recommends Meetup events by matching event topics to interests in a user profile.

*Historical Django project, 2015.*

## How recommendations work

1. The project imports Meetup topics and fetches events for each topic.
2. It matches those topics to the skills listed in a user's profile.
3. It groups matching events into an email digest.

The [management commands](eventsin/app/management/commands/) handle imports and notifications. The [data models](eventsin/app/models.py) describe how users, topics and events relate to each other.

The original Meetup and email integrations are included for reference.
