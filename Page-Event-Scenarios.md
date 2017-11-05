Use this page to document the different possible page events in order (the control msgs). This will be used to work out the best approach for cache replays. Entries with an * come from the client, everything else comes from the server.

## New Client page

'server connected', 'ready for content'*

## Client page closed (e.g. tab/window closed)

'server disconnected'

## Client page reload

'server disconnected', 'server connected', 'ready for content'*