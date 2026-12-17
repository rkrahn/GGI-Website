# Gamma Games Interactive Website
The repository for the Gamma Games Interactive website, published with GitHub Pages.

## Moving to gammagamesinteractive.com
Do these together, when you are ready to switch the domain over from the old server:

1. In the domain's DNS settings, point the root domain at GitHub Pages with four `A` records:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and add a `CNAME` record for `www` pointing to `rkrahn.github.io`.
2. In the repository's **Settings → Pages**, enter `gammagamesinteractive.com` as the custom domain
   (GitHub adds a `CNAME` file to the repo), wait for the DNS check, then tick **Enforce HTTPS**.
3. In `index.html`, change the `og:url` and `og:image` addresses from
   `https://rkrahn.github.io/GGI-Website/` to `https://gammagamesinteractive.com/`.
