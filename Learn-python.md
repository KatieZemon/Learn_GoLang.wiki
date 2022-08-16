Sample python script where command takes a long time to run and we want to kill the command after we reach a timeout value. Once we reach the timeout, we print
```    
    timeout_s = 8  # how many seconds to wait
    try:
        proc = subprocess.run(cmd.split(), stdout=subprocess.PIPE, timeout=timeout_s)
        return proc.stdout.decode()
    except subprocess.TimeoutExpired as e:
        print(e.stdout.decode())
        print('Timeout for rollout status command expired')
        return ""
```

Sample python script where command takes a long time to run and we want to kill the command after we receive something specific in output or after we reach a timeout value
```
# Executes command until command returns deploy_success_message or until timeout is reached
# We do this because there is a bug where kubectl rollout status is hanging for around 10 mins even after we get success message
# More info: https://gitlab.com/gitlab-org/gitlab/-/issues/343148
# TODO: When this bug is resolved in K8s then we can simplify this logic and rely on K8's built-in --timeout
def system_execute(cmd: str, timeout_seconds: int) -> str:
    print("Executing command " + cmd)
    sys.stdout.flush()

    p = subprocess.Popen(cmd.split(), stdout=subprocess.PIPE, stderr=subprocess.PIPE)
    os.set_blocking(p.stdout.fileno(), False) # Allows us to read from the stdout file before file is closed
    start = time.time()
    full_output = ''
    while time.time() - start < timeout_seconds and deploy_success_msg not in full_output:
        new_stuff = p.stdout.read()
        if new_stuff:
            print(new_stuff.decode())
            sys.stdout.flush()
            full_output += new_stuff.decode()
        time.sleep(0.1)

    # Timeout logic
    if p.poll() is None:
        p.kill()

    print(f'start time {start}')
    print(f'end time {time.time() - start}')
    return full_output
```