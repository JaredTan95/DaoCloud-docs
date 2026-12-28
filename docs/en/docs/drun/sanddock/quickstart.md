# Create and Access a Sandbox

Create a sandbox from a Python template and run a command in its terminal to verify that it can execute code.

## Prepare a Python template

1. Open __Cloud Native AI__ → __Sandbox__. Verify that the target cluster has an available resource pool and that you can create sandboxes in the target Atespace.
2. Under __Templates__, select the cluster and Atespace. You can reuse an existing template that runs a long-lived process and includes Python 3.
3. To create a template, select __Create Template__ and enter `python-demo`. Choose an image with Python 3 and `sleep`. Enter the full image reference with its SHA256 digest in the format `registry.example.com/team/python@sha256:<digest>`. Set the startup command to `sleep` with the argument `infinity`, configure resources, and submit.

## Create the sandbox

1. Under __Sandboxes__, select __Create Sandbox__. Choose the cluster and Atespace that contain the template.
2. Enter `agent-demo`. Names must contain 1–63 lowercase letters, digits, or hyphens and start and end with a letter or digit.
3. Set __Start source__ to __Template__ and choose your Python template.
4. Leave __Deny all outbound__ selected for this example. If your task needs HTTPS access, select __Allow a domain list__ and enter at least one domain. Separate multiple domains with spaces or commas.
5. Select __Start immediately after creation__ and submit. Wait for the sandbox to reach the running state.

## Verify code execution

Open __Terminal__ on the sandbox details page and run the following command in the Python container. The expected output is `3`.

```bash
python3 -c "print(1 + 2)"
```

If the terminal cannot connect, verify that the sandbox is running and the portal gateway supports WebSocket connections.
To keep your environment, [suspend the sandbox or create a snapshot](snapshots.md).
