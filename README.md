# best-cf-domains-personal

自动维护的 Cloudflare 优选域名清单，供 edgetunnel 优选订阅汇聚使用。
每 3 小时检查 domains.txt 中的域名是否仍解析到 Cloudflare IP 段，失效自动剔除，
输出 best-cf-domain.txt（格式：域名:443#优选 | 域名）。

种子域名参考 LancelotRar/best-cf-domains。
