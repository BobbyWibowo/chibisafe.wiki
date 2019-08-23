* Toggle MB/MiB for file size display.  
For now the dashboard & album pages are hard-coded to use MiB, but the homepage is hard-coded to MB.  
Server side is using MB for size configs, and Cloudflare is also using MB for their cache limits.  
First thing first, either MB or MiB, both homepage and dashboard need to be uniform, and MB is definitely a better default unit.