# Roadmap

[Português](ROADMAP.pt-BR.md)

Topics by area and level. Suggested order: delivery basics (CI/CD) and SEO first, payments next to the Nidaris work, selling in parallel with the first client.

## SEO

### Level 1: basics

- [ ] How search engines work
  - How does a page get into the index?
  - What do search engines read on a page?
  - Why does a new site take time to rank?
- [ ] Technical SEO basics
  - Which tags does every page need?
  - How do I build a sitemap and submit it?
  - What makes a URL structure clean?
- [ ] Local SEO
  - What goes into a Google Business Profile?
  - How do the name, address and phone number stay consistent across sites?
  - How do I ask customers for reviews?

### Level 2: intermediate

- [ ] Performance and Core Web Vitals
  - Which metrics does Google report?
  - Which tools measure them?
  - What usually makes a small business site slow?
- [ ] Structured data
  - What is schema markup?
  - Which fields does a local business need?
  - How do I test the markup?
- [ ] Measuring with Search Console
  - Which reports matter for a new site?
  - How do I see which searches bring visits?
  - How often should I check?

## Payments

### Level 1: basics

- [ ] Payment flow concepts
  - Which parties take part in a payment?
  - What is the difference between a payment intent, a charge and a payout?
  - Where does my code run in this flow?
- [ ] Pix in Brazil
  - How is a Pix charge created and confirmed?
  - How long does a charge stay valid?
  - What fees do providers charge?
- [ ] Card payments and gateways
  - Which providers support Pix, card and subscriptions?
  - How are fees and settlement times different?
  - What do I need to open an account?

### Level 2: intermediate

- [ ] Webhooks and signatures
  - Why do payments depend on webhooks?
  - How is the signature of a notification checked?
  - What happens if my server is down when the notification arrives?
- [ ] Idempotency and retries
  - What is idempotency?
  - How do I store processed event ids?
  - How do I test a duplicate event?
- [ ] Subscriptions and billing
  - Which states can a subscription be in?
  - What happens to a customer's access when a payment fails?
  - How do I handle cancellation and refunds?
- [ ] Testing payments safely
  - How do sandbox accounts work?
  - How do I simulate a webhook locally?
  - Which cases go into automated tests?

### Level 3: advanced

- [ ] Payments security and compliance
  - Which data must never touch my server?
  - How do I store API keys?
  - Which rules apply to customer data under LGPD?

## Delivery

### Level 1: basics

- [ ] CI and CD concepts
  - What runs on every push?
  - What is the difference between delivery and deployment?
  - Which parts of CI/CD do Railway and Netlify already do for me?
- [ ] First GitHub Actions workflow
  - What are a workflow, a job and a step?
  - How do I read a failed run?
  - How do secrets reach a workflow?
- [ ] Deploying with Railway and Netlify
  - Which branch deploys to production?
  - How are environment variables set for each service?
  - How do I roll back a bad deploy?
- [ ] Environment variables and secrets
  - Which values are secrets?
  - What do I do if a secret was committed?
  - How do local and production settings differ?

### Level 2: intermediate

- [ ] Automated tests in CI
  - How do I run a database for tests in CI?
  - How do I make failing tests block a merge?
  - How do I keep the pipeline fast?
- [ ] Security checks in CI
  - Which tool checks vulnerable dependencies?
  - Which tool finds secrets in the repository?
  - How do I handle a finding that is a false alarm?
- [ ] File storage for uploads
  - Why can files saved on the server disappear after a deploy?
  - What are object storage and volumes?
  - How do I serve private files safely?

### Level 3: advanced

- [ ] Backups and monitoring
  - How is the database backed up?
  - How do I get an alert when the site is down?
  - How do I test a restore?

## Selling

### Level 1: basics

- [ ] Offer and packages
  - What does each package include?
  - Which package fits a business that only needs a page?
  - What is not included, and how do I say so?
- [ ] Pricing: setup plus monthly
  - What does the monthly fee cover?
  - What do similar tools charge?
  - What discount do launch clients get, and in exchange for what?
- [ ] What I learn from the client
  - How does the business take bookings today?
  - What costs them time or money?
  - What would they pay to fix it?

### Level 2: intermediate

- [ ] Capturing business rules (follows "What I learn from the client" from Level 1)
  - Which questions reveal the rules of the business?
  - How do I write a rule so it can become a test?
  - What goes in the back end and what stays on the screen?
- [ ] Proposals and simple contracts
  - What goes into a proposal?
  - Who owns the site and the domain?
  - What happens when the client stops paying?
- [x] Software licenses
  - What can people do with code that has no license?
  - What is the difference between permissive and copyleft?
  - Which license fits each of my projects?
- [x] Trademarks and INPI
  - How do I know if a name already has an owner?
  - Which class does a project fall in?
  - How does registration work and what does it cost?
- [ ] LGPD basics
  - Which personal data does a booking system store?
  - What must a privacy notice say?
  - How do I handle a request to delete data?
- [ ] Content and portfolio
  - What do I record while I build?
  - What does a short case study include?
  - Where do I publish it?
