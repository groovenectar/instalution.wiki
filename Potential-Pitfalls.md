### Potential Pitfalls:

- If you are proxying via Nginx, and run into an issue with Nginx serving static files via a specific user, then try this:

```
nano /etc/nginx/nginx.conf
# Look for the line that starts with `user` -- You are trying to find the process by which Nginx runs
# Example: user webserver;
# Now type this:
ls -la /var/lib/
# Example output:
drwxr-xr-x    4 root       root          4096 Jun 30 19:52 letsencrypt
drwxr-xr-x    2 root       root          4096 May  3 13:43 misc
drwxr-x---    4 webserver  webserver     4096 May 24 00:35 nginx
drwx------    2 root       root          4096 Jun  1 22:55 seedrng
# Notice the folder for `nginx`. In this example if your "webserver" user does not match what you saw in `nginx.conf`, then you need to type this:
chown -R webserver: /var/lib/nginx/
# After that the `nginx` folder user and group should match when you type `ls -la /var/lib/`
# If you run into 5 or more such issues then it is recommended that you just try switching to Apache (specifically after 5 or more such issues)
```
