# Settle Dubai — site foundation

Plain static HTML/CSS for setteldubai.com, built to deploy on GitHub Pages the
same way as the lyco.tokyo site: no build step, no framework, no JavaScript
dependencies. One shared stylesheet (`assets/style.css`).

## Structure

```
index.html                                             Homepage (brief-ordered layout)
reviews/virtuzone-review.html                          Review template + framework (research in progress)
guides/open-business-bank-account-dubai-non-resident.html  Guide template + honest structural copy
tools/cost-estimator.html                              Working in-browser estimator (user-entered figures only)
tools/bank-readiness-checker.html                      Working in-browser checklist quiz (no email gate)
about.html                                             Brand-voice about page (no personal profile, by design)
how-we-make-money.html                                 Funding model, no-paid-rankings pledge
methodology.html                                       Sources, 5 criteria, scoring rules
editorial-standards.html                               Editorial rules and corrections practice
affiliate-disclosure.html                              Referral disclosure (labelled links, rel="sponsored")
disclaimer.html                                        Not-an-adviser disclaimer
assets/style.css                                       Light warm-white, near-black ink, one deep-teal accent, amber for scores only
CNAME                                                  setteldubai.com
sitemap.xml / robots.txt                               All built pages, setteldubai.com URLs
```

## Editorial rules baked into this build

- No fabricated prices, scores, ratings or hands-on-testing claims anywhere.
  Unresearched figures are marked "research in progress / to be researched"
  with the rule that publication requires a named source + checked date.
- Scores, when published, are only the average of the 5 criterion scores.
- No real name or personal profile anywhere — the site is brand-run by design
  ("Settle Dubai editorial team"). Do not add author names/photos.
- No agency patterns: no callback/lead forms, no chat bubbles, no gold or
  skyline imagery, no testimonial walls.
- The homepage newsletter form is a non-functional placeholder (HTML comment
  marks it) until a mailing-list provider is connected.

## Remaining deployment steps (need the user — NOT done in this build)

1. **Create the GitHub repository** (user's GitHub account) and push this
   `site/` folder's contents as the repository root.
2. **Enable GitHub Pages** on the repository (Settings → Pages → deploy from
   the default branch, root folder). The `CNAME` file already contains
   `setteldubai.com`, so Pages will pick up the custom domain.
3. **DNS at Onamae** (お名前.com, where setteldubai.com is registered,
   お名前ID 27517385): point the domain to GitHub Pages —
   - Apex `setteldubai.com`: A records to GitHub Pages' published IPs
     (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153),
     or an ALIAS/ANAME to `<user>.github.io` if Onamae supports it.
   - Optional `www`: CNAME to `<user>.github.io`.
   - Verify the exact current values in GitHub's Pages custom-domain docs at
     setup time; do not copy them from memory.
4. In GitHub Pages settings, confirm the custom domain shows setteldubai.com
   and enable **Enforce HTTPS** once the certificate is issued.
5. Configure domain email forwarding (ImprovMX pattern, as on lyco.tokyo) and
   publish the contact address on `about.html`.
6. After launch: submit `sitemap.xml` in Google Search Console.

## Next content steps (after deployment)

- Complete the Virtuzone pricing research (provider's published pages +
  official sources), fill the pricing table with source + checked date, then
  score the 5 criteria.
- Write Shuraa and RAKEZ reviews on the same template.
- Add bank-by-bank pages (Wio Business, Mashreq NeoBiz, RAKBANK,
  Emirates NBD) with sourced, dated requirements.
- Register for the Virtuzone and Shuraa referral programmes; only then add
  labelled referral links (`rel="sponsored"`) to the reviews.
