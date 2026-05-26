# Local SEO Audit

Audit date: 2026-05-26

Local site: `http://localhost:8080`

Source: restored EasyWP WordPress backup running in Docker.

## Runtime Notes

This audit uses the restored local WordPress runtime, not production directly.

Local-only plugins/drop-ins were disabled so the site can run outside EasyWP:

- Redis `object-cache.php`
- EasyWP must-use plugin
- NitroPack
- Image Optimization

These changes are local Docker runtime state only and should not be treated as production SEO decisions.

## Where SEO Data Lives

Most SEO-relevant data is in the WordPress database, not flat files:

- Pages/posts: `wp_posts`
- Elementor and Yoast metadata: `wp_postmeta`
- Yoast settings: `wp_options`
- Redirect rules: `wp_redirection_items`
- Taxonomies: `wp_terms`, `wp_term_taxonomy`, `wp_term_relationships`

Runtime files are inside the WordPress Docker volume at `/var/www/html`, especially:

- Themes: `/var/www/html/wp-content/themes`
- Plugins: `/var/www/html/wp-content/plugins`
- Uploads: `/var/www/html/wp-content/uploads`

## Content Inventory

Published local content found:

- 28 pages
- 13 posts
- 121 media attachments
- 16 enabled Redirection plugin rules

WordPress is indexable locally:

- `blog_public`: `1`
- Permalink structure: `/%postname%/`
- Front page: page ID `1361`
- Yoast XML sitemap enabled

Sitemap and robots checks:

- `http://localhost:8080/sitemap_index.xml` returns `200`
- Sitemap includes `post-sitemap.xml` and `page-sitemap.xml`
- `robots.txt` allows crawling and points to the Yoast sitemap

## Sample Crawl Results

All sampled URLs returned `200` locally:

| URL | Title length | Description length | H1 count | Notes |
| --- | ---: | ---: | ---: | --- |
| `/` | 64 | 131 | 1 | Good baseline for main keyword. |
| `/psihoterapija-beograd/` | 64 | 135 | 1 | Strong service landing page. |
| `/psiholog-beograd/` | 65 | 152 | 1 | Description is near the upper comfortable length. |
| `/psiholosko-savetovaliste-beograd/` | 62 | 135 | 1 | Good local-intent page. |
| `/psihoterapija-vracar/` | 53 | 134 | 1 | Local page is present. |
| `/psihoterapija-novi-beograd/` | 45 | 128 | 1 | Local page is present. |
| `/bracna-psihoterapija/` | 49 | 133 | 1 | Service page is present. |
| `/online-psihoterapija/` | 65 | 139 | 1 | Title is a little long but acceptable. |
| `/porodicna-psihoterapija/` | 60 | 114 | 1 | Good baseline. |
| `/grupna-terapija/` | 57 | 138 | 1 | Good baseline. |
| `/gestalt-psihoterapija/` | 57 | 131 | 1 | Good baseline. |
| `/o-nama/` | 62 | 139 | 1 | Good team/trust page. |
| `/kontakt-podaci/` | 50 | 126 | 1 | Good local conversion page. |
| `/blog/` | 47 | 139 | 0 | Missing H1 in rendered crawl. |
| `/milica-jeremic/` | 50 | 141 | 1 | Therapist page indexed. |
| `/milijana-lazovic/` | 52 | 124 | 1 | Therapist page indexed. |
| `/sandra-bandovic/` | 51 | 138 | 1 | Therapist page indexed. |
| `/svetlana-ristic/` | 51 | 131 | 1 | Therapist page indexed. |
| `/katarina-djordjevic/` | 53 | 132 | 1 | Therapist page indexed. |
| `/lenka-jankovic/` | 52 | 137 | 1 | Title has a stray trailing `v`. |
| `/napad-panike-sta-raditi/` | 59 | 140 | 1 | Strong blog/article target. |
| `/kako-izabrati-psihoterapeuta/` | 62 | 155 | 1 | Description is long; H1 includes a decorative checkmark. |

## Initial Findings

1. Core local/service SEO structure is already fairly strong.
   The site has dedicated pages for `psihoterapija beograd`, `psiholog beograd`, `psihološko savetovalište beograd`, Vračar, Novi Beograd, online therapy, couples therapy, family therapy, group therapy, and Gestalt therapy.

2. Some pages rely on fallback title templates instead of custom Yoast titles.
   Therapist pages and several newer informational pages have empty `_yoast_wpseo_title` values in the database, although rendered titles are generated. These should be reviewed manually so each important page has an intentional title.

3. `/blog/` needs attention.
   The rendered page has no H1 in the sampled crawl. The database also has a Yoast noindex value on the Blog page, while the rendered robots meta appeared indexable locally. This mismatch should be checked in WordPress admin before changing anything.

4. One rendered title has an obvious typo/artifact.
   `/lenka-jankovic/` renders as `Lenka Janković - Psihoterapija Beograd CentarCeres v`. The trailing `v` should be removed.

5. Local pages can be improved with clearer geographic intent.
   Vračar and Novi Beograd pages exist and should be treated as important location landing pages. Check whether they include address/location proof, nearby landmarks, internal links from homepage/service pages, and consistent calls to action.

6. Therapist pages are likely useful trust assets.
   Each therapist page is indexable and has a focused H1. Next review should check bio depth, credentials, schema opportunities, internal links to relevant therapy/service pages, and image alt text.

7. Redirect inventory exists but has not been reviewed.
   Redirection plugin has 16 enabled rules. These should be exported/reviewed before any URL changes.

8. Structured data should be reviewed next.
   Yoast organization data exists, but company name fields appear partly empty while logo/alternate names are populated. Therapy service pages may benefit from clearer Organization, LocalBusiness/ProfessionalService, Person, and FAQ schema if already present content supports it.

## Suggested Next Steps

1. Export a full page/post SEO inventory to a review table.
2. Review and fix the obvious metadata issues first: Blog H1/noindex mismatch and Lenka title artifact.
3. Audit internal links between homepage, main service pages, location pages, therapist pages, and contact page.
4. Review the 16 redirect rules before changing URLs.
5. Check media alt text and file usage for homepage, therapist portraits, and service pages.
6. Review schema output on homepage, service pages, therapist pages, and contact page.
