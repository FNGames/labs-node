# Sample collection check, Node liveness version

Here is a Node liveness project in JavaScript that handles this case. Matches the donor to the lab order when a sample is taken.

Capture at the collection desk, match against the order photo, then print the label.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
