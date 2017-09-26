adChain version of Ads.txt

---

## STRATEGY

---

Sources (to be added to):
- https://digiday.com/marketing/open-letter-publishers-ads-txt-adopt-blocked/
- https://digiday.com/media/uk-publishers-also-lag-adopting-ads-txt/
- Courtney Burke (WA Post); more insight to come from her when meeting scheduled
- Various other ads.txt articles and mentions
- Jordain (Index Exchange)

Everything that is being said in this article is common sense coming from a business standpoint; publishers’ only job should be to focus on creating quality content. If advertisers want to reach the audience that the publisher most identifies with, then they advertise on the domain and pay to have the opportunity to reach that audience, and should defend their spend as best as possible by layering on safety vendors and using the most up-to-date protocols they can; the publishers should make an effort to clean up their site if they want to attract that spend, but they know they’ll get the spend no matter since they are constantly pushing out quality and unique content. This makes them slow to adopt strong security features, because the economic incentive is not strong enough (meaning there isn’t a large-enough amount of adver. spend being removed from coming to them). If there is a hint of spend migrating away, they will of course adjust to the easiest solution (i.e. one that provides them with the most amount of return with the least amount of work). 

This is all extremely basic and sensical. 

So, naturally, instead of choosing the best solution- a sever-side, secure solution- pubs would much rather choose a surface level (band-aid) solution that handles most of their issues (i.e. ads.txt) based on what was just discussed above- their unwillingness to go too far out of their way. So, knowing this, we probably want to appeal to them by creating the most lightweight, yet secure version of ads.txt, or a variation, available to all, including non-TAG members, and then make money by facilitating logging and dispute resolution between known/registered eth addresses (mapping to pubs in the registry), eventually ending up providing the ability for instant dispute resolution and payment settlement via MetaX smart contracts.

The main points from the sources/articles provided above:
- "Ads.txt is fairly easy to implement."
- "Blockchain may figure things out in a few years, but Ads.txt can help today"
- "Looking to adopt Ads.txt as soon as the 4th quarter of 2017"
- "If you don't implement the code, there is a strong chance that your site will be shut out from many buyers, and your yield will decrease dramatically"
- "The IAB’s ads.txt crawler shows 3,561 publishers have adopted it, among them major brands like The New York Times and Fox News, though the majority are more long-tail publishers. “It’s going to take the comScore top 100 publishers adopting for it to get the scale needed by the buy side"
- "For our premium publishing partners, ads.txt adoption will soon become mandatory expectation before we continue investment, with our long-tail partners following suit."
- "While the tool isn’t a complete fix to all ad fraud, it’s a significant step for buy and sell side to combat what is a growing black market."

---

## WHY

---

Identify main reasons why we are building on to IAB's Ads.txt initiative:

Ads.txt is great; it's simple, solves the problem TODAY, and does not take much for publishers to implement

- Pros of ads.txt:
	* simple design
	* not resource intensive
	* easily to update
	* very little learning curve to implement
	* others?

- Cons of ads.txt:
	* synchronization issues between parties
	* susceptible to social engineering (is ours as well?)
		-> how do we address?
	* requires DSP to create web-scraper/no centralized place of querying
		-> we address by hitting an endpoint of a central (yet decentrally hosted) registry
	* spelling and data input issues (is ours susceptible as well?)
		-> how do we address?
	* no backlog of history/changelog
	* others?

## DLS

- Pros of ads.txt:
	* simple design
	* not resource intensive
	* easily to update
	* very little learning curve to implement
	* central database where advertisers can query
	* changelog/history
	* updated events emitted
	* HEAVY PRO for advertiser
	* NEED HEAVY PRO for publisher
	* others?

- Cons of ads.txt:
	* must go through middleman to verify domain in order to be added to the DLS registry
		** key is whitelisted; proves the domain can't be spoofed
	* others?

---

## BUILD

---

Rough Action Plan (to be developed further in the next week):

- Put together rough first start of solidity version of ads.txt utilizing what Ameen had already created
- Put together guide of what a publsiher might have to do (walkthrough) in order to update their verified reseller record:
	* generated ethereum public/private keys
	* download metamask
	* acquire small amount of eth
	* acquire adtoken??
- Put together basic web-app interface sketches (pre-wireframes)
- Document basic roles/responsibilities of: SSP, DSP, Pub
- Understand and document how ads.txt registry will fit on adchain.com (master site/portal) and how it might communicate with adchain registry (independent registry vs. shared)
- Others?

---

## Domain verification

![](https://github.com/AdChain/DLS/blob/master/docs/assets/dls_domain_verification_diagram.png?raw=true)

---

## TEAM

---

Identify team members involved and roles/responsibilities (to be developed further in the next week):

- Mota - Engineering
- Praneet - Engineering/Sales Engineer/Strategy
- Edwin - DB/Tracking/Engineering
- Jon - Strategy/Sales/Adoption/BD
- Keanu - Sales/Adoption/BD
- Will - Strategy/Sales/Adoption/BD/Technical advisement
- Patrick - Strategy/Sales/Adoption/BD/Technical advisement
- Alana - Strategy/Technical advisement

---

## RESOURCES

--- 

<img width="575" alt="screen shot 2017-09-26 at 10 35 19 am" src="https://user-images.githubusercontent.com/17755587/30874852-6b2b7382-a2a6-11e7-97a2-bc3ff89f7fa4.png">