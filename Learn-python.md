# Sample python script where command takes a long time to run and we want to kill the command after we receive something specific in output or after we reach a timeout value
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