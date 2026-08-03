Welcome to the top-level wiki for Orcasound!

<img width="300" align="right" alt="orca-ferry" src="https://github.com/user-attachments/assets/9ef0edc8-da66-4da7-9432-c3be16ff9588" />

Here you can learn about Orcasound and how to listen for whales. Everyone should read the overview and then proceed to the onboarding section. 


# 1. Overview: network + community

**What is Orcasound?**

**Orcasound is a hydrophone network** in the critical habitat of the endangered Southern Resident killer whales. We began near Seattle (WA, USA), but our goal is to monitor their entire range -- from British Columbia to northern California -- for their calls, whistles, and clicks, as well as noise pollution that could harm them.

**Orcasound is an open source community** building free hardware and software solutions for bioacoustics and marine conservation. We use low-cost underwater microphone systems to listen for whales continuously through an app for community scientists which is assisted by artificial intelligence.

<img width="300" align="left" alt="Screenshot 2026-08-03 at 3 04 38 PM" src="https://github.com/user-attachments/assets/7c268982-95f2-46ee-b8ea-7791afee7bb1" />

**Orcasound is powered by volunteerism.** Some folks are divers, captains, or general volunteers who help their favorite NGO deploy and maintain a new hydrophone. Some are software designers and developers who contribute via hackathons, summer internships, or asynchronous teams. Others are retirees or working professionals who bring expertise in project management, data science, artificial intelligence, or bioacoustics to the table and build innovative new solutions for science and saving soniferous species.

**Orcasound is a do-ocracy.** If you can build it with open source tools and/or cheap hardware -- and your innovative solution works for science and sustainability --  how you do it (or hack it together) doesn't matter so much to us.

[Learn more about our community](https://github.com/orcasound/.github/wiki/Community-overview) (code of conduct, organization, governance, resources, funding, acknowledgments, recruiting, Hall of Fame)

# 2. Onboarding: How can I help?

Now that you know a bit about Orcasound and what we expect of you as you join our community, it's time to introduce yourself so we can begin to help you make a meaningful contribution to our efforts. 

We use the open source platform Zulip for community communication. You are welcome to browse [Orcasound's open Zulip channels](https://orcasound.zulipchat.com). If you're intrigued with what you see, [you're invited to join Orcasound's Zulip chat](https://orcasound.zulipchat.com/join/42uml7y5yr7n7pbc7k2icbcb/) and introduce yourself in the `#Welcome` channel. But first, consider this question:

**How do you want to contribute?**

In your introduction, let us know (1) where you're based, (2) how you found us, and (3) which role (or roles) you'd like to play:

- **Community scientist** (learn to listen for whales and take action to save them)
- **Data scientist** (help process, explore, and visualize our bioacoustic data)
- **AI developer** (help optimize our ML pipeline and finetune our models)
- **Developer** (Dev & DevOps Team: help build our open source software, managed via Github)
- **User researcher** (User Experience Research and Design Team: help design our open source software & study the experience of our users)
- **Project manager** (help manage the open source software community)
- **Hardware engineer** (help pioneer open hydrophones and marine bioacoustic hardware)
- **Hydrophone host** (help expand the network at your own seaside property or through a new organization that wants to join the network)
- **"A-team" member** (A is for Acoustics! help maintain and expand the physical hydrophone network on the ground and underwater)
- **Network administrator** (help keep the deployed software running -- at the nodes, in the cloud, and through the apps)

Of course, if none of these seem like a good fit, you're also welcome to suggest a new role that you'd like to pioneer!

# 3. Administrative guides

Practical technical guidance for monitoring & maintaining currently-deployed Orcasound software, deployments, and analytics. 

If you're an Orcasound administrator, or would like to be one, the following sections will lead you to critical how-to information across the Orcasound ecosystem.

## 3.1 The live-listening web app

The core Orcasound software is a suite of tools that make it easy to listen to live audio streams within any web browser. Because the audio data can be mapped to a date-time, the player in the web app knows the real time of the audio a listener is hearing, so community scientists can use the web app to help to annotate the live audio data.

### Orcanode

The Orcanode software generates the live audio stream from a low-cost single-board computer. We are agnostic to the hardware selected, but have mostly tested and deployed on Raspberry Pis (model 3b or 4). The Dockerized code is written in shell script or Python.

The [Orcanode wiki](https://github.com/orcasound/orcanode/wiki) covers:

* How to add a node to the network
* [How to adjust node behavior](https://github.com/orcasound/orcanode/wiki/Administration-of-network-nodes#adjust-settings-on-a-remote-node) (streaming vs research mode; sampling settings)
* How to remove a node?

### Orcasite

The Orcasite software is a browser-based web app that is deployed via Heroku and pulls audio data from Amazon S3 buckets. 

The [Orcasite wiki's administrative section](https://github.com/orcasound/orcasite/wiki/Administration-guide) covers:

* How to add a node to the web app
* How to test a node in _dev_ or _beta_ subdomains of orcasound.net
* How to add or remove a node from the production subdomain -- live.orcasound.net

## 3.2 Humans-in-the-loop real time inference system

A long-term goal of the Orcasound web app is to facilitate signal detection in live audio data by an optimal combination of human listeners and Artificial Intelligence agents. To that end we have built a machine learning pipeline that iteratively harvests live audio data that humans find interesting (indicated with a button in v2) and/or that initial models think contain orca sounds. To speed the iterative process, we have also developed annotation tools to more efficiently label our highest-value archived data (see [Annotation projects below](https://github.com/orcasound/.github/wiki#32-annotation-projects)). 

With increasing amounts of labeled data in hand, we have developed and are refining a real time inference system that utilizes a binary classifier to predict if a detected signal is a call of the endangered Southern Resident killer whales (SRKWs), or not. Dubbed "OrcaHello" by the Microsoft hacakthon volunteers who built it, the system is deployed via Azure services working from the raw audio data S3 buckets.

The OrcaHello software is maintained in the [aifororcas-livesystem repo](https://github.com/orcasound/aifororcas-livesystem).

The [aifororcas-livesystem wiki](https://github.com/orcasound/aifororcas-livesystem/wiki/Administration) has a [OrcaHello Administration page](https://github.com/orcasound/aifororcas-livesystem/wiki/Administration) that covers:

* How to add a node to the real time inference stream
* How to add or remove OrcaHello moderators (who validate raw detection candidates)
* How to add or remove OrcaHello subscribers (who receive notifications of confirmed true positives)

## 3.3 Annotation projects

* Orca Active Learning GSoC project -- [OrcaAL](https://ai4orcas.net/portfolio/orca-al/)
  * Need to add direct link to administrative documentation...
* [Pod.Cast](https://ai4orcas.net/portfolio/pod-cast-annotation-system/)
  * Need to add direct link to administrative documentation...

## 3.4 Analytics

* Orcasound's Google Analytics account
* [UX dashboard](https://www.orcasound.net/orcasound-user-data-dashboard/)
  * Need to write administration documentation, esp after GA4 upgrades...

## 3.5 Azure Cost Analysis

Multiple Orcasound projects run on Azure and generate costs for Orcasound.  A cost analysis can be obtained by those with permission, as follows:

1. Go to [portal.azure.com](https://portal.azure.com)
2. Under "Azure services", select "Subscriptions"
3. Click on the "Microsoft Azure Sponsorship 2" subscription
4. Click "Cost analysis" on the left bar (under "Cost Management")
5. Change View to "Cost by resource"
6. Change date filter to "Last 30 days"
7. Click "Download", and open the resulting .xls or .csv file
8. Sort by "Cost USD", largest to smallest

You can also see the history of per-month costs as follows:

1. Go to [portal.azure.com](https://portal.azure.com)
2. Under "Azure services", select "Subscriptions"
3. Click on the "Microsoft Azure Sponsorship 2" subscription
4. Click "Cost analysis" on the left bar (under "Cost Management")
5. Change View to "Monthly Costs View"
6. Set "Date Range" to "Last 12 months"
7. Set "Group by" to "Service name"
7. Set "Granularity" to "Monthly"

# 4. Listening & science guides

Maybe this is more of a catch-all troubleshooting guide or FAQ aimed at concerned community scientists persona? Or a general FAQ broken down by persona?

Concerned community scientist FAQ:

* Player (Confirm/deny a loop?)

Professional conservation scientist FAQ:

* Moderation guide (for human or machine detections)
  * [Automated detection moderation](https://github.com/orcasound/aifororcas-livesystem/wiki/Moderation) (OrcaHello)
  * Human detection moderation (document once live.orcasound.net admin UI is made public?)


# 5. How to build your own hydrophone network

***A guide for replicating Orcasound for another region or species***

So you, too, would like to study and help save a species that makes captivating sounds underwater? Luckily, Orcasound was built from the ground up with your goal in mind. We aspire to provide free access to our hardware and software innovations, and we try hard to document our organization, methods, and materials so you can follow our lead -- or build upon our foundation so we can follow your lead! 

This guide will give you some ideas for how to organize a new hydrophone network along with tips on optimal site selection strategies. The scientific questions you seek to answer, management goals, or educational/outreach dreams often can help guide what hardware & software options you choose, and limit startup costs. Once you have a plan, we offer details about where to get tried-and-tested hardware and how to "clone" or "fork" our software repositories and then deploy the code. Mostly our code provides ways of streaming audio data from the ocean through the cloud to your network of listeners (humans and/or machines), but we are also catalyzing new ways to create and share data products, and provide bioacoustic and noise analyses.


Outline (for linked page):
* Network organization & site selection
* Hydrophone hardware (acquisition and deployment)
  * How science, management, or education goals can constrain hardware & software options and limit startup costs
  * [Orcanode wiki](https://github.com/orcasound/orcanode/wiki)
  * Hydrophone system deployment strategies
* Open source software 
  * [Orcanode](https://github.com/orcasound/orcanode) - audio data streaming code
  * [Orcasite](https://github.com/orcasound/orcasite) - live-listening app for crowdsourced event detection and conservation action
  * [OrcaHello](https://ai4orcas.net/portfolio/orcahello) - real time inference system for killer whale detection
  * Audio data annotation tools
    * [Pod.Cast](https://ai4orcas.net/portfolio/pod-cast)
    * [OrcaAL](https://ai4orcas.net/portfolio/orca-al)
    * HALLO annotation tool
    * [WhaleDr/Megaptera](https://trello.com/c/dNJMDNZp/78-whaledr-ballena-firebase-vue-js-apache20)
  * Bioacoustic analysis & data visualization software
    * Audacity
    * [Ketos](https://meridian.cs.dal.ca/2015/04/12/ketos/) -- analyze with neural networks
    * [Koe](https://trello.com/c/Mz2wOJhR/104-koe-open-source-free-gpl3) -- segment and cluster
* [Bioacoustic inspiration](https://trello.com/b/vrDhZeGc/orcasound-bioacoustic-analysis-approaches) (an open Trello board) 
