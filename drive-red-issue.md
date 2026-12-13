# P: Drive "Network Path Was Not Found" – Noah

## Situation

Noah reported that his P: drive showed a red cross and the error "The network path was not found" since the weekend.

Other people on his team could get to the same files, and Noah had not changed anything.

## Diagnosis

Since teammates could reach the same files, the file server and share were healthy — the problem was specific to Noah's mapped drive connection. The mapping was stale or no longer valid, which is why Windows reported the network path as not found.

The fix was to remove the stale P: drive mapping and re-create it as a persistent mapping.

## Resolution Steps

1. Confirmed other team members could access the same share — ruling out a server-side problem.
2. Removed the stale P: drive mapping:

   ```cmd
   net use P: /delete

   net use P: \\server\share /persistent:yes
