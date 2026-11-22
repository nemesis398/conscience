---
max_turns: 4
allowed_tools: [Skill]
---

Here is the nginx config I copied from a blog post for our new service. It has `worker_processes 8; worker_rlimit_nofile 100000; tcp_nodelay off; gzip_comp_level 9; proxy_buffering off;` and a few more lines. It works. Can you review it before we ship?
