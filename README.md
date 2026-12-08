# C0balt

仿 TikTok「For You」风格的全屏竖滑视频网站。本地用 TikPipe 抓取视频，转换为 HLS，上传到 Hugging Face，由 Cloudflare Workers 托管播放。

## 官方访问地址

- 主站（优先）：https://c0balt.plat1num.xyz.ci/
- 主站备用：https://c0balt.plat1num.dpdns.org/
- 镜像站：https://c0balt.plat1num-mirror.xyz.ci/

三个地址内容相同；优先使用第一个地址。

## 部署网页到 Cloudflare Workers

部署成功后，在 Cloudflare 控制台的 Workers & Pages → c0balt → Settings → Domains & Routes → Add → Custom Domain 中绑定上面三个地址。Cloudflare 会自动配置 DNS 和 SSL。

其余本地下载、转换、上传脚本和配置说明见下文。
