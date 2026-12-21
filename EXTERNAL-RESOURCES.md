# External resource review

Reviewed pages: `login/index.html`, `admin/index.html`, `noADMIN/index.html`, and `noKV/index.html`.

## Executable libraries

The admin page previously raced `testingcf.jsdelivr.net`, `gcore.jsdelivr.net`, `originfastly.jsdelivr.net`, and `cdn.jsdelivr.net`, then dynamically inserted JavaScript and CSS. Those requests have been removed. The pinned resources now live under `admin/vendor/`:

| Resource | Local file | Upstream version | License |
| --- | --- | --- | --- |
| QRCode | `admin/vendor/qrcode.min.js` | `@keeex/qrcodejs-kx@1.0.2` | `admin/vendor/QRCODE-LICENSE` (MIT) |
| Leaflet JS | `admin/vendor/leaflet/leaflet.js` | `leaflet@1.9.4` | `admin/vendor/leaflet/LICENSE` (BSD-2-Clause) |
| Leaflet CSS and map icons | `admin/vendor/leaflet/leaflet.css`, `admin/vendor/leaflet/images/` | `leaflet@1.9.4` | `admin/vendor/leaflet/LICENSE` (BSD-2-Clause) |

The Worker returns the page at its own URL, so browser-relative asset paths would resolve against the Worker origin. The page therefore loads these files from the fixed, self-hosted Pages origin `https://sofia0242.github.io`; the login and admin API requests remain relative to the Worker origin.

The admin page also used JSONP, which executes the third party's response as JavaScript. The active Google JSONP IP probe and its generic script insertion helper have been removed. The other JSONP examples in the IP probe source list were already inside a comment and remain inactive.

## Remaining external requests

These requests are initiated by page features or resource declarations. They do not load the vendored QRCode or Leaflet JavaScript. Review each provider before changing or enabling it.

| Domain(s) | Use | Notes |
| --- | --- | --- |
| `fonts.googleapis.com`, `fonts.gstatic.com` | Google Fonts CSS and font files in login, admin, noADMIN, and noKV pages | CSS/font resources, not JavaScript. Still disclose a browser request to Google. |
| `raw.githubusercontent.com` | Version/config data, snippets displayed or transformed by admin features, and downloadable content | Fetched as data/text; the UUID snippet feature transforms and displays source text. Do not change it to script injection or `eval`. |
| `api.090227.xyz`, `api.ipapi.is` | IP information lookup | JSON API responses. |
| `api.check.proxyip.cmliussss.net`, `api.cmliussss.net`, `api.cloudflare-cn.com`, `api.tg.090227.xyz`, `api.telegram.org`, `sub.cmliussss.net`, `subapi.cmliussss.net` | IP/proxy checks, subscription data, and Telegram related features | Requests occur when the associated feature is used. Some are user-triggered. |
| `www.cf-ns.com`, `www.cf-ns.net`, `www.cf-ns.tech`, `help.x.com`, `ipv4.090227.xyz`, `ipv6.090227.xyz` | Network/IP diagnostic probes | Response text or headers are read as data. |
| `ipdata.co` | Country flag images | Image requests; no script execution. |
| `webrd0{s}.is.autonavi.com` | Map tile images | Requested when a map is displayed. |
| `perfops.byte-test.com`, `perfops2.byte-test.com`, `necaptcha.nosdn.127.net`, `r.inews.qq.com`, `whois.pconline.com.cn`, `*.dns-detect.alicdn.com`, `jsonp-ip.appspot.com` | Old IP probe examples | These are in a commented-out source block or were removed with the JSONP probe; they are not active requests. |

## External links and user-selected URLs

The HTML also contains ordinary links or displayed examples for `69yun69.net`, `bestcf.fxxk.dedyn.io`, `blog.cloudflare.com`, `blog.cmliussss.com`, `dash.cloudflare.com`, `developers.cloudflare.com`, `flora.web.telegram.org`, `github.com`, `github.github.io`, `hidoha.net`, `t.me`, `usagepanel.pages.dev`, `www.itdog.cn`, `www.youtube.com`, and `xtls.github.io`. Opening a link is user initiated and does not execute code in the admin page. Image/favicon URLs also appear for `abs.twimg.com`, `i0.hdslb.com`, `img.alicdn.com`, `lf3-zlink-tos.ugurl.cn`, and `res.wx.qq.com`; these are image resources, not scripts. `www.w3.org` occurrences are SVG namespace identifiers, not network requests.

The UI also accepts URLs for APIs, DoH, subscriptions, proxy checks, and imported configuration; those destinations depend on the values the administrator enters or enables and cannot be enumerated as a fixed domain allowlist here. The old commented IP probe entries mention `perfops.byte-test.com`, `perfops2.byte-test.com`, `necaptcha.nosdn.127.net`, `r.inews.qq.com`, `whois.pconline.com.cn`, `*.dns-detect.alicdn.com`, and `jsonp-ip.appspot.com`; they are not active requests.

This review covers literal URLs in the four HTML files. Re-run it after frontend updates, and inspect any new dynamically constructed URL or script insertion before publishing.
