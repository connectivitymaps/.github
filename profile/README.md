<a href="https://connectivitycloudmap.com/"><img src="https://connectivitycloudmap.com/og.png" alt="Connectivity Maps: see where the cloud lives. Interactive maps of SASE and CDN data centers." width="100%"></a>

# Connectivity Maps

Connectivity Maps is a pair of free, interactive maps of the data centers and points of presence (PoPs) behind the major SASE and CDN providers. Start at [connectivitycloudmap.com](https://connectivitycloudmap.com/).

| Map | Providers |
| --- | --- |
| **[SASE Cloud Map](https://sasecloudmap.com/)**<br>Secure Access Service Edge and Zero Trust | Cato Networks, Check Point Harmony, Cisco Umbrella, Cloudflare, Forcepoint, Fortinet (FortiSASE), iboss, Netskope, Prisma Access (PANW), Zscaler |
| **[CDN Cloud Map](https://cdncloudmap.com/)**<br>Content Delivery Networks | Akamai, AWS CloudFront, Cloudflare, Fastly, Google Cloud CDN, Oracle Cloud Infrastructure |

## About the data

We only use publicly available sources, such as the location lists that providers publish themselves. Each map lists its sources: [SASE](https://sasecloudmap.com/about), [CDN](https://cdncloudmap.com/about). The scripts that collect the data are in [sasecloudmap-data](https://github.com/connectivitymaps/sasecloudmap-data).

Locations are approximate, and many mark a city rather than a building. Some locations may not offer every service, or may cost extra. We cannot guarantee that the data is accurate or current, so use it at your own risk.

## Contributing

Is a location wrong, or a provider missing? [Open an issue](https://github.com/connectivitymaps/sasecloudmap-data/issues) or send a pull request to [sasecloudmap-data](https://github.com/connectivitymaps/sasecloudmap-data). For anything else, email [hello@sasecloudmap.com](mailto:hello@sasecloudmap.com?subject=%5BGitHub%5D%20Connectivity%20Maps).

## Built with

- **Maps:** [Protomaps](https://github.com/protomaps), [MapLibre](https://maplibre.org/), [OpenStreetMap](https://www.openstreetmap.org/), [Nominatim](https://nominatim.org/) and [GeoNames](https://www.geonames.org/)
- **Homepage:** [Astro](https://astro.build/) and [Motion](https://motion.dev/)
- **Hosting:** [Cloudflare's Developer Platform](https://developers.cloudflare.com/directory/?product-group=Developer+platform)

Inspired by [Globalping](https://github.com/jsdelivr/globalping), [Cloud Latency Map](https://github.com/databricks/cloud-latency-map), [Data Center Map](https://www.datacentermap.com/), [Cloud Infrastructure Map](https://www.cloudinfrastructuremap.com/), [Infrapedia](https://www.infrapedia.com/) and [Submarine Cable Map](https://www.submarinecablemap.com/).

## License and disclaimer

The [sasecloudmap-data](https://github.com/connectivitymaps/sasecloudmap-data) repository is available under the [MIT License](https://github.com/connectivitymaps/sasecloudmap-data/blob/main/LICENSE). Trademarks, logos and brand names belong to their owners and are used only for identification.

The creators are Cloudflare employees, but this is a personal project. It is not affiliated with or endorsed by Cloudflare or any provider shown.
