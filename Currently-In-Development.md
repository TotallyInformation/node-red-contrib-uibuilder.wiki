This page highlights what I'm currently working on. Expect to see this appear in the next release.

- Expose control messages from client to server
  - Add a new output port to the node just for control messages
- Add new switch to node that, if disabled (defaults to ON), does NOT copy the index.(js|css) files to the local folder if they are not found. Note that the index.html file will always be copied over if not found because without it, you won't get a web page.